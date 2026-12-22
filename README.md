# Ink Checklist

**Handwritten checklists that sit on your Windows desktop like sticky notes, and follow you to your phone.**

![Ink Checklist on a laptop and a phone](docs/images/hero.png)

Created by **Sabari** · [rscube.in](https://rscube.in) · Status: private beta (Windows app + phone web app). Store releases for Windows, Android and iOS are planned.

> The screenshots show made-up sample checklists, not real data. The source code is private; see [Source code](#source-code).

**Read the full project document:** [on GitHub](docs/PROJECT-DOCUMENT.md) · [as a PDF](docs/Ink-Checklist-Project-Document.pdf). It covers the architecture, data model, sync, reminders, the phone app, security, 16 challenges we faced and how we solved them, testing and the roadmap.

---

## Why I built it

I plan my day by hand: I write my to-do list with a pen in a note-taking app. But a page of handwriting has no checkboxes, no way to tick things off, and nothing that reminds me when something is due. Typed to-do apps have all of that, but I lose the speed and feel of writing.

Ink Checklist keeps the handwriting and adds what was missing: every line you write becomes a task with its own box, ticking it strikes the line through, any line can have a reminder that keeps ringing until it's done, and the same checklists are on my phone when I'm away from the desk.

## What it does

- **Write naturally.** Pen, mouse or finger. Each line you write gets its own checkbox; indent a line to make it a sub-task of the one above. You can also type a line.
- **Tick to finish.** A hand-drawn tick appears and the line is struck through. A task with sub-tasks completes when its sub-tasks do.
- **Reminders that don't give up.** Set a time on any line. It rings 15 minutes before, at the time, and then every 10 minutes until you tick it, snooze it or stop it, on the laptop and the phone.
- **Sticky notes for the desktop.** Checklists stay open beside your work, live in the system tray, can show in Alt+Tab, and start with Windows. Several checklists a day, each with its own colour.
- **Everything in one list.** A home view groups every checklist by day, with live previews, progress and search by date or typed text.
- **On your phone too.** An installable phone app shows the same checklists. Tick, write or add a new checklist there and it appears on the laptop within seconds. It works offline and catches up when you're back online.

## Screenshots

**A checklist on the laptop**, with sub-tasks, ticks and reminders, and the same checklist when a reminder rings:

<p>
  <img src="docs/images/laptop-note.png" width="49%" alt="A handwritten checklist with ticked lines, sub-tasks and two reminder times">
  <img src="docs/images/laptop-ring.png" width="49%" alt="The same checklist with a reminder ringing, offering Mark done, Remind me in 10 min and Stop reminders">
</p>

**All checklists**, grouped by day, with progress and search:

<img src="docs/images/laptop-home.png" width="70%" alt="The home list showing checklists for today, yesterday, earlier this week and December">

**On the phone**: the list, a checklist open for writing, and reminder setup:

![Three phone screens: the checklist list, an open checklist, and the reminder settings](docs/images/phone-screens.png)

## How it works

```mermaid
flowchart LR
  subgraph Laptop["Windows laptop · Electron"]
    direction TB
    N["Note windows<br/>pen canvas"] --> M["Main process<br/>local store, tray, reminders"]
    M <--> S["Sync window<br/>Firebase SDK"]
  end
  subgraph Firebase["Firebase · free tier"]
    direction TB
    A["Authentication<br/>email + password"]
    F[("Firestore<br/>users/{uid}/notes")]
  end
  subgraph Phone["Phone"]
    direction TB
    P["Phone web app<br/>offline cache"]
    X["ntfy app<br/>notifications"]
  end
  S <-->|sync| F
  F <-->|sync| P
  S -->|scheduled reminders| R["ntfy.sh"]
  P -->|scheduled reminders| R
  R --> X
```

More diagrams (sync, reminders, handwriting, updates) are in the [project document](docs/PROJECT-DOCUMENT.md).

Each device keeps its own full copy of the checklists and works without a connection. Both sign in with the same account, the phone app itself is served by Firebase Hosting, and Firestore is the meeting point: a change goes up from one device and is pushed down to every other device signed in to the same account.

What happens when a task is ticked on the phone:

```mermaid
sequenceDiagram
  participant Phone
  participant Firestore
  participant Laptop
  participant ntfy as ntfy.sh
  Phone->>Phone: draw the tick, save locally
  Phone->>Firestore: write only the changed field
  Phone->>ntfy: cancel this task's 14 scheduled reminders
  Firestore-->>Laptop: push the change
  Laptop->>Laptop: merge with its own copy, redraw the note
  Laptop->>Laptop: stop ringing for that task
```

## Engineering decisions

**Offline-first sync with a three-way merge.** Every device remembers the last version it saw from the server (its "base") for each checklist. When something changes, it compares three versions: its base, its own copy and the server's copy. Changes made on different devices to different strokes, ticks or reminders are combined instead of one overwriting the other. The laptop keeps its bases on disk, so after a restart it can still tell what the phone changed while the laptop was off, including checklists deleted on the phone.

**Handwriting stored as data, not pictures.** Each stroke is a list of points with pen pressure, so the checklist redraws crisply at any size and two devices can merge stroke by stroke. Firestore doesn't allow nested arrays, so each stroke's points are packed into a compact string and unpacked on the other side.

**Reminders that can't fire twice.** A phone can't run a timer when the app is closed, so each reminder is sent ahead of time to ntfy.sh as a series of 14 delayed notifications (15 minutes early, on time, then every 10 minutes for two hours). Every message gets a fixed ID made from the checklist, the line and the time. Whichever device schedules first wins, sending it again just replaces it, and ticking the task cancels the whole series. A small planner compares what should be scheduled with what has been, so moving a reminder's time cancels the old series and sends the new one.

**Turning ink into lines.** Strokes are assigned to a line by a vote of their points, allowing for letter tails (g, y, p) that dip into the line below, so a tail never creates a stray checkbox. The strike-through is drawn through the middle 40% of the actual ink, so it crosses the words even when someone writes on the ruled line, and lone specks (an accidental tap) are ignored when working out how long the line is.

**Phone updates that can never half-apply.** In beta, a phone ended up running a mix of old and new files: one cached page plus new code, stuck on "Loading". The fix: every version is cached as one complete set, filled in a single step when it installs. When a new version takes over, open screens reload into it once. Before shipping, I recreated that broken phone state in an automated test and confirmed the update repairs it on the first open.

**Privacy and security.** Firestore rules let a signed-in user read and write only their own `users/{uid}` folder, and Google's servers enforce that, not the app. Reminder channels are random per account. The Firebase web settings inside the apps identify the project but aren't secrets.

**Tested like a product.** The sync code is tested against an in-memory stand-in for Firebase, so two simulated devices can edit, tick and delete at the same time. Browser tests drive the phone app the way a person would, and end-to-end tests run the real Windows app. 51 automated checks run with one command, with no network and no real accounts.

## Tech stack

| Area | Choice | Why |
|---|---|---|
| Windows app | Electron, HTML canvas, plain JavaScript | Frameless sticky-note windows, tray and notifications on Windows; the note view is shared with the phone app |
| Phone app | Installable web app with a service worker | One codebase for Android and iPhone, works offline, no store needed during beta |
| Accounts and sync | Firebase Authentication + Cloud Firestore | Real-time sync with an offline cache, per-user security rules, a generous free tier that doesn't pause when idle |
| Hosting | Firebase Hosting | Serves the phone app and deploys the security rules in one step |
| Phone reminders | ntfy.sh delayed messages | Notifications at exact times on Android and iPhone without running a server |
| Build | esbuild, electron-builder (NSIS installer) | Small bundles and a standard Windows installer |
| Tests | Playwright (browser and Electron), Node | Real-app end-to-end tests plus fast logic tests |

## Roadmap

- [x] Handwritten checklists with ticks, sub-tasks and reminders on Windows
- [x] Phone app with sync, offline use and reminders
- [x] Home list with previews and search
- [ ] Friends-and-family beta with in-app feedback
- [ ] Self-updating Windows app
- [ ] Account deletion and a privacy notice
- [ ] Microsoft Store, Google Play and App Store releases
- [ ] Native push notifications through Firebase Cloud Messaging

## Source code

The source code is kept in a private repository while the app is prepared for store release. I'm happy to walk through it in an interview or share access for collaboration. Contact me through [rscube.in](https://rscube.in).

## License

© 2026 Sabari ([rscube.in](https://rscube.in)). All rights reserved. See [LICENSE](LICENSE).

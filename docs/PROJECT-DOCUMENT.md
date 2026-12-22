# Ink Checklist: Project Document

**Handwritten checklists for Windows and phone, with sync and reminders**

| | |
|---|---|
| **Author** | Sabari · [rscube.in](https://rscube.in) |
| **Version** | 2.0.4 |
| **Date** | December 2026 |
| **Status** | Private beta: Windows app and phone web app. Store releases planned. |

> All screenshots use made-up sample checklists. The source code is private.

---

## Contents

1. [Summary](#1-summary)
2. [The problem](#2-the-problem)
3. [What the app does](#3-what-the-app-does)
4. [Architecture](#4-architecture)
5. [How a checklist is stored](#5-how-a-checklist-is-stored)
6. [How sync works](#6-how-sync-works)
7. [Reminders](#7-reminders)
8. [From handwriting to tasks](#8-from-handwriting-to-tasks)
9. [The phone app](#9-the-phone-app)
10. [Security and privacy](#10-security-and-privacy)
11. [Challenges we faced and how we solved them](#11-challenges-we-faced-and-how-we-solved-them)
12. [Testing](#12-testing)
13. [Technology choices and alternatives](#13-technology-choices-and-alternatives)
14. [Release history](#14-release-history)
15. [Roadmap](#15-roadmap)
16. [Glossary](#16-glossary)

---

## 1. Summary

Ink Checklist turns handwriting into a working to-do list. You write tasks with a pen, mouse or finger on a ruled sticky note. Every line becomes a task with its own checkbox, ticking a box strikes the line through, and any line can carry a reminder that keeps ringing until the task is done. The notes live on the Windows desktop beside your work, and the same checklists are on your phone, where you can tick, write and get reminders too.

It is built as a Windows desktop app (Electron) and an installable phone web app that share one note view and one sync engine. Firebase provides accounts, real-time sync and hosting on the free plan, and ntfy.sh delivers reminders to the phone at exact times.

## 2. The problem

I plan my day by hand. Writing a list with a pen is faster and more natural than typing, and I remember it better. But a page of handwriting in a note-taking app is only a picture:

- there are no checkboxes, so there's no satisfying way to tick a task off;
- nothing reminds me when something is due, and nothing keeps reminding me until it's done;
- the page isn't in view while I work in other windows;
- it isn't on my phone when I'm away from the desk.

Typed to-do apps solve all of that, but they lose the speed and feel of writing. The goal was to keep the handwriting and add what was missing.

## 3. What the app does

**Write naturally.** Write with a pen, mouse or finger. Each line you write gets a checkbox. Indent a line and it becomes a sub-task of the line above. Right-click (or long-press) a box to join a line to the one above when one task runs over two lines. You can also type a line.

**Tick to finish.** Tapping the box draws a hand-drawn tick, fades the line and strikes it through. Ticking a task ticks its sub-tasks; ticking the last sub-task ticks the task; unticking a sub-task unticks the task.

**Reminders that don't give up.** Any line can have a reminder. It rings 15 minutes early (on by default), at the time, and then every 10 minutes for up to two hours until you tick it, snooze it ("Remind me in 10 min") or stop it. A reminder missed while the laptop was asleep still rings when it wakes, up to 12 hours late. The same reminders arrive on the phone.

**Sticky notes for the desktop.** Checklists open as small frameless windows that stay beside your work. They can be pinned on top, coloured, shown in the taskbar and Alt+Tab or kept out of them, and opened with keyboard shortcuts. The app lives in the system tray and can start with Windows. You can have as many checklists a day as you like.

**Everything in one list.** A home view shows every checklist as a card with a live preview, grouped into Today, Yesterday, Earlier this week and by month, with progress such as "3/5 done". You can search by date ("14 Dec", "Monday") or by typed text.

**On your phone too.** The phone app shows the same checklists. Tick, write or create a checklist there and it appears on the laptop within seconds, and the other way round. It works offline and catches up when the connection returns.

<p>
  <img src="images/laptop-note.png" width="49%" alt="A handwritten checklist with ticks, sub-tasks and reminder times">
  <img src="images/laptop-ring.png" width="49%" alt="The same checklist while a reminder rings">
</p>

![The home list](images/laptop-home.png)

![Three phone screens](images/phone-screens.png)

## 4. Architecture

![Architecture diagram](diagrams/architecture.png)

| Part | Runs where | What it does |
|---|---|---|
| **Note windows** | Laptop (Electron renderer) | Pen canvas, checkboxes, ticks, typing, reminder pop-up, ringing bar |
| **Home list** | Laptop (Electron renderer) | Cards with previews, sections by day, search, delete |
| **Main process** | Laptop (Electron main) | Saves checklists to `checklists.json` (with a backup copy), opens windows, tray menu, rings laptop reminders, starts with Windows |
| **Hidden sync window** | Laptop (Electron, invisible) | Runs the Firebase SDK, merges changes, schedules phone reminders |
| **Phone app** | Phone browser, installed to the home screen | The same note view inside a phone layout, a list of cards, offline cache |
| **Authentication** | Firebase | Email and password accounts; both apps sign in to the same account |
| **Cloud Firestore** | Firebase | One document per checklist under `users/{uid}/notes`, pushed to every signed-in device in real time |
| **Hosting** | Firebase | Serves the phone app and deploys the security rules |
| **ntfy.sh + ntfy app** | Public service + phone | Holds scheduled reminder messages and delivers them as phone notifications |

Each device keeps a complete local copy and works without a connection. Firestore is the meeting point: devices never talk to each other directly.

## 5. How a checklist is stored

On the laptop, all checklists are saved in one JSON file in the user's app-data folder, written atomically with a backup copy so a crash can't corrupt it. In the cloud, each checklist is one Firestore document:

```
users/{uid}/notes/{checklistId}
{
  "created": "2026-12-21T10:12:00.000Z",
  "color": "white",
  "strokes": {
    "s7f3k2": { "row": 0, "c": "black", "w": 2.5, "t": 1,
                "p": "812,404,55;818,398,61;826,391,64;..." }
  },
  "texts":  { "5": { "v": "Pay electricity bill", "c": "black" } },
  "done":   { "0": true, "3": true },
  "joined": {},
  "alarms": { "1": { "time": "16:30", "date": "2026-12-21", "early": true,
                     "sched": "2026-12-21 16:30" } }
}
```

- **Strokes are data, not pictures.** Each stroke is a list of points with x, y and pen pressure, so it redraws crisply at any size and two devices can merge stroke by stroke. Firestore doesn't allow arrays inside arrays, so the points are packed into a compact string (`x,y,pressure;...`, stored as whole numbers) and unpacked on the other side.
- **Lines are keys.** `done`, `texts`, `joined` and `alarms` are keyed by line number, so ticking line 3 changes exactly one field: `done.3`.
- **Laptop-only fields stay on the laptop.** Window position and size, whether a note is open or pinned, and the laptop's ringing state are never uploaded.
- **Settings.** A small document at `users/{uid}` holds the account's private reminder channel name.

## 6. How sync works

### Three-way merge

Each device remembers, for every checklist, the last version it saw from the server: its **base**. When the server sends a change, the device compares three versions field by field:

![Three-way merge](diagrams/merge.png)

Because the comparison is per field (one stroke, one tick, one reminder), edits made on two devices at the same time are combined instead of one overwriting the other. Only the changed fields are written back, never the whole document. Anything this device changed that the server doesn't have yet is sent up, so both devices end up with the same result.

### A tick on the phone, step by step

![What happens when a task is ticked on the phone](diagrams/tick-sequence.png)

### Restarts and deletions

The laptop saves its bases to disk. After a restart, it can still tell which differences came from the phone while the laptop was off and which are its own unsent edits. Deletions are worked out from the first fresh answer from the server: a checklist that was synced before, wasn't touched in this session and is no longer on the server was deleted on another device, so it is removed locally too.

### Offline

Both apps use Firestore's offline cache. Changes made offline are queued and sent when the connection returns; the phone shows a small "Offline" banner meanwhile.

## 7. Reminders

### On the laptop

The main process checks reminders continuously. Each one can ring 15 minutes early, then at the time with a chime, and then every 10 minutes for two hours. The note window comes to the front with the line highlighted and three buttons: **Mark done**, **Remind me in 10 min** and **Stop reminders**.

### On the phone

A phone web app can't run a timer while it's closed, so each reminder is sent ahead of time to ntfy.sh as a series of delayed messages that the ntfy app turns into notifications:

![Reminder timeline](diagrams/reminder-timeline.png)

- **Fixed IDs make it safe.** Every message's ID is built from the checklist, the line and the reminder time. Sending the series again replaces it, so the laptop and the phone can both schedule without creating duplicates. Ticking the task deletes every remaining message by its ID.
- **A planner keeps it right.** For each reminder, the app compares what should be scheduled with what has been (the `sched` field). If the time changed, it cancels the old series and schedules the new one; if the task was ticked or stopped, it cancels. The planner runs on every change and every 10 minutes, so reminders more than three days away (ntfy's limit) are scheduled when they come within range.
- **Private channels.** Each account gets a random channel name. Messages open the right checklist at the right line when tapped.

## 8. From handwriting to tasks

![How strokes become lines](diagrams/handwriting-lines.png)

- **Which line a stroke belongs to.** The page is ruled into 48-pixel lines. Each point of a stroke votes for a line, and ink up to 17 pixels below a ruled line still counts as the line above, because people write sitting on the line and letters like g, y and p dip below it. Neighbouring strokes and the most recent writing break close votes, so a word stays together on one line.
- **Sub-tasks and joined lines.** A line that starts well to the right is a sub-task of the nearest main task above it, with a smaller box. A joined line belongs to the line above and has no box of its own.
- **Where the strike goes.** The strike is drawn through the middle 40% of the line's actual ink, ignoring the tallest letters and the deepest tails, so it crosses the words wherever they sit. Typed lines are struck through the middle of their small letters.
- **Lone specks.** A tiny dot far from the words (usually a tap) is left out when working out how long the line is, so the strike stops at the last word. Dots on i and j and full stops next to a word still count.

## 9. The phone app

The phone app is an installable web app served by Firebase Hosting. It reuses the laptop's note view inside a frame, through a small bridge that connects it to the phone's sync engine, so writing and ticking behave the same on both. On a narrow screen the page is scaled to fit and a finger scrolls; choosing a pen colour switches the finger to writing.

### Updates that can never half-apply

![How an update reaches the phone](diagrams/update-sequence.png)

A service worker keeps each version of the app in its own complete cache, filled in one go when that version installs. The phone therefore always runs one consistent set of files, and opens instantly, even offline. When a new version is published, the next open finds it, downloads every file fresh, switches over, deletes the old cache and reloads into the new version on that same open. Every file is served with `Cache-Control: no-cache`, so the browser always checks for a newer copy.

## 10. Security and privacy

**Each user sees only their own data.** Firestore security rules, enforced on Google's servers, allow a signed-in user to read and write only their own folder:

```
match /users/{uid}/{document=**} {
  allow read, write: if request.auth != null && request.auth.uid == uid;
}
```

A modified app or someone else's program can't get past this, because the check isn't in the app.

- **The Firebase web settings aren't secrets.** The settings built into both apps only say which project to talk to. Sign-in plus the rules protect the data.
- **Reminder channels are private by obscurity.** Each account's ntfy channel is a random name; the app tells users to keep it private, because anyone who knows it can read that account's reminders. Moving to Firebase Cloud Messaging (see the roadmap) removes this.
- **No personal data in public.** The public repository contains only documentation and made-up screenshots. Commits use GitHub's private no-reply email address.

## 11. Challenges we faced and how we solved them

Each challenge is written as: what happened, why, what we changed, and how we confirmed it.

### 11.1 Letter tails created extra checkboxes

- **What happened:** Writing a word with a g or y sometimes put a stray checkbox on the line below.
- **Why:** A stroke was placed on the line where most of it sat. Long tails that dipped below the ruled line could tip that decision, or start a new line on their own.
- **Fix:** Strokes are now placed by a vote of their points, with a 17-pixel "tail zone" under each ruled line that still counts as the line above, plus tie-breakers that keep a word together. Existing checklists were re-sorted once with the new rule.
- **Check:** Automated tests write words with tails across lines and confirm no extra boxes appear.

### 11.2 Ticking on the phone didn't stop the laptop's reminder

- **What happened:** After ticking a task on the phone, the laptop could still try to keep the phone reminders scheduled.
- **Why:** When merging, the laptop kept its own copy of the reminder's "scheduled" marker instead of the phone's, which had already cleared it.
- **Fix:** The laptop now keeps only its own ringing state (fired, snoozed, last ring) from its local copy; everything else about a reminder, including the scheduled marker, comes from the merge.
- **Check:** The two-device simulation ticks on the "phone" and confirms all 14 messages are cancelled exactly once and the laptop agrees.

### 11.3 Checklists deleted on the phone came back after a laptop restart

- **What happened:** A checklist deleted on the phone while the laptop was off reappeared on the laptop, and was uploaded again.
- **Why:** After a restart, the laptop couldn't tell "deleted elsewhere" from "new here and not uploaded yet".
- **Fix:** The laptop saves its merge bases to disk. A checklist it had synced before, that it didn't change in this session and that the server no longer has, was deleted elsewhere, so it is removed locally.
- **Check:** Restart scenarios in the simulation: erase on the phone, create on the phone, delete on the phone, each while the laptop is "off".

### 11.4 No Firebase emulator in the test environment

- **What happened:** The official Firebase emulator couldn't be downloaded where the tests run.
- **Fix:** Small in-memory stand-ins for Firebase Auth and Firestore, swapped in at build time. Several simulated devices share one stand-in "server", so two-device behaviour is tested without any network or real accounts.
- **Check:** The same sync code runs against the stand-in in tests and against Firebase in production.

### 11.5 Building a Windows installer on Linux

- **What happened:** The installer build needs Wine on Linux, and Wine crashed during the build.
- **Why:** The 32-bit Wine pieces were missing, and some memory settings in the build environment upset it.
- **Fix:** Installed 32-bit Wine and ran the build with a clean environment. The step that writes auto-update metadata still fails harmlessly after the installer is complete, so the build checks for the installer itself.

### 11.6 Closing a checklist on the phone jumped back in history

- **What happened:** Closing an open checklist sometimes went back to an earlier checklist instead of the list.
- **Why:** The note view lives in a frame, and navigation inside the frame was being added to the browser history.
- **Fix:** Each checklist opens in a fresh frame, and links that open a checklist directly (from a reminder) are replaced in history rather than added.

### 11.7 Card previews drawn in the wrong font

- **What happened:** Typed lines on the home list cards sometimes appeared in a plain serif font.
- **Why:** The cards were drawn before the handwriting font had loaded.
- **Fix:** Both font weights are loaded before any card is drawn.

### 11.8 The phone showed the sign-in screen while still signed in

- **What happened:** On the iPhone, the app often opened on the sign-in screen even though the user had never signed out.
- **Why:** On opening, Firebase first confirms the saved sign-in online, and the app also waited for the user's settings before showing anything. On mobile data that could take longer than the app's 6-second safety net, which then showed the sign-in form. iPhones also reload home-screen apps often, so it happened a lot.
- **Fix:** The app remembers on the device that someone is signed in and shows "Opening your checklists…" until Firebase answers, however long that takes. Settings load in the background. On iPhone Safari, the sign-in page explains that Safari and the home-screen icon keep separate sign-ins.
- **Check:** A test delays Firebase's answer by 9 seconds and confirms the sign-in form never appears and the list opens on its own.

### 11.9 The reminder channel could be replaced when starting offline

- **What happened (found during review):** If the app started without a connection, it could create a brand-new reminder channel. Once back online, that would replace the channel the phone had subscribed to, and reminders would stop arriving.
- **Fix:** A new channel is created only when the server itself confirms there is none.
- **Check:** A test with an existing channel confirms it is never replaced.

### 11.10 The strike line landed between the lines

- **What happened:** On a ticked task, the strike line ran through the empty gap above the words instead of through them.
- **Why:** The strike was drawn at a fixed height (the middle of the ruled row), but people often write sitting on the ruled line, lower than that.
- **Fix:** The strike is drawn through the middle 40% of the line's actual ink, and the fade covers the same area. This applies on the laptop, the phone and the card previews.
- **Check:** Tests measure the drawn strike's pixels against the ink's position.

### 11.11 A stray dot stretched the strike to the edge of the page

- **What happened:** One ticked line's strike ran all the way to the right edge.
- **Why:** The saved data showed a single dot far to the right of the word: the click that had brought the note window to the front. The strike was stretched to reach it.
- **Fix:** Lone specks far from the words are ignored when working out the strike's length. A click that only brings a window to the front no longer leaves a dot. Deliberate dots and writing straight after the window comes up are still kept.
- **Check:** A test uses a copy of the real line and confirms the strike stops at the word; another confirms a focus click leaves no ink.

### 11.12 The iPhone was stuck on "Loading" after an update

- **What happened:** After an update was published, the iPhone app showed "Loading your checklists…" forever, and the version line was missing.
- **Why:** Two things together. The address the home-screen icon opens (the site's root) could be served from a cached copy for up to an hour, while the other files weren't. And the old service worker updated its cache one file at a time. The phone ended up with the old page and the new code, which crashed while starting.
- **Fix:** Every version is now cached as one complete set, filled in a single step; every file is served with `no-cache`; the app reloads itself into a new version; and optional parts of the page can no longer stop the app from starting.
- **Check:** A test recreates the exact broken state (version 2.0.0 working, 2.0.1 arriving mixed), publishes the fix, and confirms the phone repairs itself on the first open, later updates arrive on their own, there is no reload loop, and it still works offline.

### 11.13 The fix had a trap of its own, caught by the test

- **What happened:** The first version of the update fix froze the app during an update.
- **Why:** The new service worker reloaded the page while it was still switching over. The page's files could only load after the switch-over finished, and the switch-over was waiting for the page to reload, so each waited for the other.
- **Fix:** The reload happens after the switch-over and only for pages that didn't reload themselves.
- **Lesson:** Reproducing the real failure in a test before shipping the fix found a bug that would have frozen the app on real phones.

### 11.14 The laptop's sync status could stay at "syncing" after a restart

- **What happened (found during review):** After a restart with no changes, the laptop might never report "Synced".
- **Why:** Firestore first answers from the local cache. When the server then confirms nothing changed, it doesn't send an update unless asked to report that kind of change.
- **Fix:** The app asks Firestore to report when data switches from cached to confirmed, so the status and the deletion check happen straight away.

### 11.15 Publishing the project without exposing personal details

- **The approach:** GitHub can't hide some folders of a repository, so the project is split into a private repository (all source code and tests) and a public one (this documentation and made-up screenshots). Firebase settings, installers and archives are kept out by `.gitignore`.
- **Email:** The first push was rejected by GitHub's email protection because the commits carried a personal address. The commits were re-stamped with GitHub's private no-reply address before publishing.
- **A pattern that matched too much:** The rule meant to skip the built phone app at the top of the project (`phone/`) also skipped the phone tests in `tests/phone/`. It was anchored to the top (`/phone/`) and the missing files were added.

### 11.16 Tests that failed only near midnight

- **What happened:** A reminder test failed when run just before midnight.
- **Why:** It set a reminder "30 minutes from now" using the new time but today's date, so after midnight the reminder was in the past and correctly not sent.
- **Fix:** The test takes the date from the reminder time too.

## 12. Testing

All tests run with one command against the in-memory Firebase stand-in, with no network and no real accounts. **51 automated checks** pass on the current version.

| Area | What is tested |
|---|---|
| Sync logic | Document format, field-level diff, three-way merge and conflicts, reminder planning, cancelling |
| Two devices | Upload after sign-in, ticks both ways, simultaneous edits merging, 14 reminders scheduled once and cancelled on tick, deletes, no write loops, restarts |
| Phone app | Sign in, list, open, tick, write, close, open from a reminder link, Mark done, New, slow sign-in, sync error messages |
| Phone updates | Recovery from the mixed-version state, updates on first open, no reload loop, offline |
| Laptop note | Lines and tails, sub-tasks, typing with Enter, undo, strike position, stray dots, focus clicks |
| Laptop app (end to end) | The real Electron app: account creation, sync with a simulated phone, the home list, the version line |

Browser tests use Playwright to drive the apps the way a person would, and the end-to-end tests launch the real Windows app. Screenshots from each run are kept for review.

## 13. Technology choices and alternatives

| Decision | Chosen | Alternatives considered | Why |
|---|---|---|---|
| Desktop app | Electron | Native Windows (WinUI/.NET) | Frameless sticky windows, tray and notifications on Windows, and the same note view and sync code as the phone app |
| Phone app | Installable web app | Native Android and iOS apps first | One codebase for both phones, no store fees or reviews during the beta, instant updates |
| Backend | Firebase (Auth, Firestore, Hosting) | Supabase, own server | Real-time sync with an offline cache built in, per-user security rules, a free plan that doesn't pause when idle, no server to run |
| Phone reminders | ntfy.sh delayed messages | Firebase Cloud Messaging with a scheduler | Exact-time notifications on Android and iPhone without running any server code during the beta |
| Handwriting | Vector strokes on a canvas | Saving images | Crisp at any size, small to sync, mergeable stroke by stroke |
| Build | esbuild, electron-builder (NSIS) | Webpack, MSIX | Fast, small bundles and a standard Windows installer |

## 14. Release history

| Version | Highlights |
|---|---|
| 1.0 | Handwritten checklist windows with checkboxes, ticks and reminders; tray; several checklists a day |
| 1.1 | Sub-tasks, and more lines by pressing Enter |
| 1.2 | Option to show notes in the taskbar and Alt+Tab |
| 1.3 | Letter tails no longer create extra boxes; existing notes re-sorted |
| 1.4 | Home list of all checklists with previews, sections and search |
| 2.0 | Accounts and sync with Firebase, phone app, phone reminders through ntfy |
| 2.0.1 | Strike line through the actual ink; no false sign-in screen; reminder channel protected |
| 2.0.2 | Phone updates that can't half-apply, self-reloading updates, sync problems shown on screen |
| 2.0.3 | Stray dots ignored by the strike; focus clicks leave no ink |
| 2.0.4 | Version and credit shown on the laptop and phone |

## 15. Roadmap

- **Friends-and-family beta**, with an in-app feedback button.
- **Self-updating Windows app**, so testers get fixes without reinstalling.
- **Account deletion and a privacy notice**, which the app stores require.
- **Native push notifications** through Firebase Cloud Messaging, replacing ntfy.
- **Store releases:** Microsoft Store, Google Play (new personal developer accounts must first run a closed test with at least 12 testers for 14 days) and the App Store via TestFlight.

## 16. Glossary

| Term | Meaning |
|---|---|
| **Electron** | A way to build desktop apps with web technology; used for the Windows app |
| **Installable web app (PWA)** | A website that can be added to the phone's home screen and behaves like an app, including working offline |
| **Service worker** | A small script the browser keeps for a web app; it serves the app's saved files and handles updates |
| **Cloud Firestore** | Google's real-time cloud database, part of Firebase |
| **Security rules** | Firestore's server-side rules that decide who may read or write each document |
| **Three-way merge** | Combining two sets of changes by comparing both with the version they started from |
| **Base** | The last version of a checklist a device saw from the server |
| **ntfy.sh** | A public notification service that can deliver messages to a phone at a scheduled time |
| **Stand-in (mock)** | A small fake version of a service, used in tests instead of the real one |

---

© 2026 Sabari ([rscube.in](https://rscube.in)). All rights reserved.

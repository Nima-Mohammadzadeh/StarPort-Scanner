> Superseded: an earlier design for rewinders only, never approved. Kept for its ideas. `docs/handoff.md` wins where they differ:
> the app has its own repo and covers encoders too.

# Rewind app: a standalone Android app

Date: 2026-12-28 · Status: waiting for approval

Replaces these parts of `2026-12-22-rewind-app-design.md`: approach A, "Rewind screens", "Android app" and "Order of work".
Its scan table, marking rules, and "Job Manager" and "Security" sections still apply.

## Why

The rewind operators get an app of their own. It talks to Job Manager directly, and there is no rewind page in the browser.

## Decided by the user

- A standalone Android app with its own screens, not Job Manager's pages in a frame.
- No browser rewind page. The old read-only `/rewind` page goes too.
- One label per trigger pull. Completed jobs wait up to 7 days for rewinding.

## Approaches

- **Fully native (picked).** Own screens, opens without Wi-Fi, direct control of trigger, sound and vibration. Screen changes need
  a new install on each scanner.
- **App around Job Manager's pages.** Was picked on 12/22. Less to build, but the user doesn't want browser screens.

## What stays, goes and gets built

| Part | What happens |
|---|---|
| Marks, reprint files, finish, archive rules, restore | Stay as built on `feat/rewind-app` |
| Office screens: reprints waiting, Mark printed, Rewound | Stay as built |
| `/api/rewind/jobs`, `/api/rewind/lookup` | Stay. The Zebra floor page uses them too |
| `rewind.html`, `rewind_page.js`, `rewind_core.js` and their tests | Go. Their rules and test cases are carried over to the app first |
| Help for the browser rewind page | Rewritten for the app |

## The app

Kotlin, in `android/` in this repo, Android 8 or later, named "Rewind".

1. **Set up:** scan the QR sign in Settings, or type Job Manager's address. The app tests it before saving.
2. **Name:** pick from the rewinder names in Settings.
3. **Jobs:** open jobs, and completed ones still waiting for rewind. Scanning a tag or a ticket barcode opens its job.
4. **Rolls:** number, labels, encoding status, Rewound, bad-label count.
5. **Rewind a roll:** each pull shows right roll or wrong roll by colour, large text, sound and vibration. Buttons: **Mark bad**,
   **Range from**, **Finish roll**.
6. **Unsent work:** what is waiting, and anything Job Manager refused, with the reason.
7. **Scan test and settings:** what the scanner sent, RFID power, address, version.

## Without Wi-Fi

- The app opens and shows jobs it has loaded before, with the time they were loaded.
- On a roll already open, it compares the tag with the roll's first and last EPC. It shows the answer with "Not confirmed", never
  plain green. Any other tag shows "Not checked".
- Marks are saved on the scanner and send by themselves later. Job Manager checks each one again. Refused marks stay visible.
- Send and Finish wait for the connection.

## Changes in Job Manager

- `/api/rewind/config` also returns the oldest app version it accepts. An older app says to update, and keeps its unsent marks.
- Send and Finish take an ID made on the scanner, as marks already do, so a lost reply can't send a reprint twice or show a false error.
- Settings, Tablets and handhelds: a Rewind app panel with rewinder names and a QR sign holding only the address.
- The branch's database step moves from 13 to the next free number on main (16 today).

## Not in the first version

Continuous reading, sequence checking, encoder actions (they keep the Zebra floor page), automatic app updates, Google Play,
sign-in. As today, anyone on the shop network can reach Job Manager; names are a record, not proof.

## Order of work

1. **Job Manager:** merge main, make the changes above, drop the browser screens, fix the open review findings, full review.
2. **Scanner check:** a small app with only the DataWedge setup and Scan test, run on the real scanner. If RFID does not come through
   DataWedge, stop and agree another way.
3. **The app.**
4. **Trial** on a real scanner against the demo sandbox, before any real job.

Each is its own pull request.

## Testing

- Job Manager: the existing tests, plus repeated Send and Finish, the version answer and the renumbered database step.
- App: unit tests carrying over every case in the two JavaScript test files, and emulator runs with made-up scans.
- Only the trial on a real scanner proves the trigger, the RFID range and reading one label on a wound roll.

## Needed from the user

The exact scanner model. RFID through DataWedge is listed only for MC3300R, RFD40, RFD90, TC53E, EM45 and ET6X.

## My calls (please check)

- The offline check covers only the roll already open.
- The app is installed by copying the APK to each scanner.
- Encoders stay on the browser floor page. Moving them into the app would be a later project.

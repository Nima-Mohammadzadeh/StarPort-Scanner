# Handoff: one Android app for encoders and rewinders

## Two repos

| Repo | What goes there |
|---|---|
| This repo, the app (`StarPort-Scanner` is a working name) | All Android code, its tests, its design and its releases |
| `Nima-Mohammadzadeh/StarPort-JobManager` | The server: jobs, serials, marks, reprint files, office screens. Python and Flask |

- No Android code goes in the Job Manager repo, and no server code in the app repo.
- In Job Manager, read `CLAUDE.md` first. Its rules on production data, serials and tests apply.
- The two meet only at the server calls. Write them down in Job Manager as `docs/app-api.md`, with an example request and answer for
  each, taken from the tests or the demo sandbox. The app is built against that file.
- Job Manager reports the oldest app version it accepts, so the two can be released at different times.
- If this session can't open one of the repos, say so and ask the user to give it access. Don't guess what a call returns.
- Branches, commits and files named below are all in the Job Manager repo, unless they say otherwise.
- An earlier rewinder-only design is in this repo at `docs/earlier/2026-12-28-rewind-only-design.md`. It was never approved.

## Goal

Build one standalone Android app (APK) for DataWedge barcode and RFID scanners. It talks directly to Job Manager, the Flask app
in the Job Manager repo. It replaces the browser pages that handhelds and tablets used.

- **Encoders** pull the trigger on a tag, see its roll, and start, pause, resume, complete or reopen it, or change its printer.
- **Rewinders** check labels while rewinding a finished roll, mark the bad ones, send them for reprint and finish the roll.

Both start the same way: pull the trigger, see which job, roll and label it is.

## Start here

The one-app design is not written or approved. Don't write app code yet.

1. Ask the open questions below, one at a time.
2. Write a short design and get the user's approval.
3. Write a plan, then build in the order below.

## Decided by the user

- A standalone app with its own screens. Not a web page, and not a wrapper around web pages.
- No browser pages for handhelds. `/rewind` and `/floor` are being removed.
- Encoders and rewinders share one app.
- The app has its own repo.
- One label per trigger pull, not continuous reading while the roll spins.
- A completed job waits up to 7 days for its rolls to be rewound before it archives itself.

## Open questions for the user

1. Do the same people encode and rewind, or are they separate teams with their own scanners?
2. What is the exact scanner model? It is an Android pistol grip with a barcode scanner. That it reads RFID through DataWedge is not
   confirmed. Zebra lists that only for MC3300R, RFD40, RFD90, TC53E, EM45 and ET6X.

## Suggested, not yet approved

- Kotlin, Android 8 or later.
- Set up by typing Job Manager's address or scanning a QR sign that holds it. Then pick a name from a list.
- Without Wi-Fi the app opens and keeps marks on the device, then sends them later. A label the server hasn't checked is never
  plain green.
- Encoder actions (Start, Complete and so on) need a connection.
- Installed and updated by copying the APK to each scanner. Each release is an APK attached to a GitHub release in the app repo.
- The signing key never goes in a repo. The user keeps a backup: without it, an update means uninstalling the app first.
- No sign-in, same as today: anyone on the shop network can reach Job Manager. Names are a record, not proof.

## Branches

| Branch | State |
|---|---|
| `chore/remove-rewind-page` | Pushed. On 2026-12-29 it was not merged and had no pull request at its last commit. Removes the browser pages. Merge it before starting the server work |
| `feat/rewind-app` | Pushed, unfinished, at `57a475f`. Server side for rewinding, plus browser screens that are no longer wanted |

### Keep from `feat/rewind-app`

- `reprints.py` and `reprint_file.py`: marks, drafts, Send, and a reprint file holding only the marked labels.
- The mark, send, printed, retry and rewound routes in `app.py`, the archive rules, and restore support.
- The desktop Reprints screens: reprints waiting, **Mark printed**, Rewound.
- The tests for all of these.

### Drop from it, but copy the rules into the app first

- `templates/rewind.html`, `static/rewind_page.js`, `static/rewind_core.js`.
- `rewind_core.js` and `tests/rewind_core_test.js` hold the rules for right roll or wrong roll, one tag per pull, ranges and unsent marks.

### Before merging it

- It is far behind main and conflicts in 12 files, including `app.py`, `migrations.py` and `tools/restore_backup.py`. Main has since
  moved modules into `jobmanager/`. Porting the kept parts onto a new branch from main may be easier than merging.
- Its database step is number 13, which main now uses for something else. Main is at 15, so use the next free number.
- The last commit (demo data, help, changelog) was never reviewed, and its full test run isn't confirmed.
- Send and Finish need an ID made on the device, as marks already have, so a lost reply can't send twice or show a false error.
- Small review findings still open:
  - an uncalculated formula in a heading cell copies as blank (`reprint_file.py`)
  - `_build_reprint` can leave files behind if a second pass fails before the save
  - two overlapping posts of one mark, with a change to the job at the same moment, can refuse once

## Server calls already on main

| Call | Use |
|---|---|
| `GET /api/rewind/jobs` | Open jobs, priority first |
| `GET /api/rewind/jobs/<id>` | One job: rolls, hold, proof, ready checks |
| `POST /api/rewind/lookup` `{raw, job_id}` | What a tag or ticket is. `job_id` may be blank |
| `POST /api/jobs/<id>/rolls/<n>` `{status, operator, note, hold_ok}` | `running`, `paused` or `complete` |
| `POST /api/jobs/<id>/rolls/<n>/printer` `{printer, operator, hold_ok}` | Start on a printer, or move |
| `POST /api/jobs/<id>/ready` `{line, answer, done, operator}` | Close a Ready to run check |
| `GET /api/printers` | Printers and which are busy |
| `GET /api/floor/config` | Encoder names and printers. Roll tracking on the desktop uses it too |

A job on hold refuses an action until it is sent again with `hold_ok: true`, after the person confirms.

The old encoder page shows how all this fitted together, including scan timing. See it with
`git show c9f3d56:templates/floor.html`. Its DataWedge settings are in `git show c9f3d56:docs/floor-page.md`, and its scan tests in
`git show c9f3d56:tests/floor_scan_test.js`.

## Scan rules to keep

- Two or more different tags in one pull are refused, and none is used. The old page counted tags within 400 ms as one pull.
- The same tag again within 1.5 seconds is ignored, for a held trigger. A different tag is accepted at once.
- A new scan replaces what is on screen. A failed scan clears it, so no button can act on the wrong roll.
- A scan never marks a label bad. The person taps **Mark bad**.
- A scan is never dropped silently, even while a question is open.

## Must never happen

- A serial number is reused, or new serials are taken for a reprint.
- A reprint file holds a label nobody marked.
- A mark is lost, or saved twice because it was retried.
- A label shows green when the server hasn't checked it.

## Order of work

1. **Server** (Job Manager repo): port the kept parts of `feat/rewind-app` onto main, without the browser screens. Add
   `docs/app-api.md` and the oldest app version it accepts.
2. **Scanner check** (app repo): a small APK that only sets up DataWedge and shows what the scanner sends. The user runs it on the real
   scanner. If RFID doesn't come through DataWedge, stop and agree another way.
3. **The app** (app repo).
4. **Trial** on a real scanner against the demo sandbox, before any real job.

Steps 1 and 2 don't depend on each other, so they can run at the same time in separate sessions. Make each step its own pull
request. A cloud session can't reach the scanner or the shop network, so the user has to run steps 2 and 4.

## To confirm on the real scanner

- Barcode and RFID both working from one trigger.
- How several tags from one pull arrive: one message or many.
- Whether tags arrive as hex or as text.
- Whether another RFID app is holding the reader.
- A power level that reads one label on a wound roll.

## Working rules

- Never run the real Job Manager or touch live data. Use `mock_demo/run_mock.py` and the tests.
- Ask the user before pushing or opening a pull request.
- Leave the "Generated with Claude Code" line off pull request descriptions.
- Use short, plain words with the user, and say what was and wasn't tested.

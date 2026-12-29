# StarPort Scanner: design

Date: 2026-12-29 · Status: **approved by the user, 2026-12-29**

Where this differs from `docs/handoff.md`, this wins. Items marked **(my call)** were proposed by Claude and approved with the design.

## Why

Encoders get Job Manager's Roll tracking in their hand. Rewinders stop using pen and paper. Today each rewinder keeps their own notes,
so nobody else can see progress, where a roll was left, or which tags were bad.

## Decided by the user

- One standalone Android app with its own screens and its own repo. No browser pages.
- Encoders use a Zebra scanner with a pistol grip. They check tags now and then and at the end, and track rolls.
- Rewinders use a fob with Serial Magic. They check the start of a roll, spin through it, and note bad tags and where they left off.
- Some jobs need the bad label printed again for the same spot. Others use a replacer roll printed ahead.
- One label per scan. A completed job waits up to 7 days for rewinding before it archives itself.

## Two ways to scan

| | Encoder | Rewinder |
|---|---|---|
| Device | Zebra scanner, looks like an MC3300 | Android tablet or phone, with the fob |
| How the tag arrives | DataWedge hands it to the app | Serial Magic types it, and the app catches the typing |
| Still to confirm | Exact model, and that it reads RFID through DataWedge | Device model and Android version |

- Both go through the same rules after that, so a scan means the same thing on either device.
- The scan screen always listens for the fob. Nobody has to tap a box first. While a note is being typed, a scanned tag is still
  treated as a scan and kept out of the note.
- On first start the app asks for Job Manager's address, then **Encoder** or **Rewinder**, then a name from a list. All three can be
  changed in settings. **(my call)**

## Encoder

Scan a tag and its roll appears: job, roll, label number, printer, and whether the tag's data is right for the job. The buttons are
**Start, Pause, Resume, Complete, Reopen** and **Change printer**. They change the same rolls as Roll tracking on the PC.

- A job on hold shows the reason and asks before going on. A job with open Ready to run checks shows them.
- With no tag to scan, pick the job from a list or scan the ticket's barcode.

## Rewinder

```
+--------------------------------+
| <  Roll 3 of 7           Dana  |
+--------------------------------+
|  RIGHT ROLL              green |
|  Label 204 of 15,000           |
|  [ Mark bad ]  [ Can't scan ]  |
+--------------------------------+
|  Bad: 2    Left off: 204       |
|  88         Damaged            |
|  140-141    No read            |
|  Note: splice near the core    |
+--------------------------------+
|  [ Stop here ] [ Finish roll ] |
+--------------------------------+
```

1. **Pick a job.** The list shows how many rolls are waiting, in progress and rewound. Each roll shows who has it, where they left off
   and how many labels are bad. Everyone sees the same list.
2. **Check the start.** Scan the first label. Green with **FIRST** means it is the roll's first label. Any other label from the roll
   shows its number and "Not the first label". The roll is now yours. Someone else can take it over after a warning. **(my call)**
3. **Spin and check.** Scan anything that looks wrong and tap **Mark bad**. A reason is optional. A scan never marks a label by itself.
4. **Can't scan.** A dead tag can't say which label it is. Scan the good label on each side of it, and the app works out the ones
   between and asks before marking them. At the end of a roll, one side is enough. **(my call)**
5. **Stop here** saves the last good scan as the place to pick up. **Notes** are free text for anything else.
6. **Finish roll** records who and when. It can be undone.

### Replacing a bad label

The first bad label on a job asks how that job replaces labels. The answer is kept for the job and can be changed for one label.
**(my call)**

- **Print it again:** it goes in a reprint request, with the same data and no new serial. The rewinder taps **Send**.
- **Used the replacer roll:** the bad label is recorded and nothing is reprinted. The label that replaced it is not recorded.
  **(my call)**

A label is never both. Marking needs a roll with one serial per label, so jobs such as GO2 get notes and Finish only.

## What a scan shows

| Scan | Shown |
|---|---|
| Label on this roll | Green, with its number |
| Same job, another roll | Red, with the roll it is from |
| Another job, wrong product, wrong data, not ours | Red, with Job Manager's reason |
| Two different tags at once | Red. Neither is used |
| No Wi-Fi | Grey, "Not checked". Never green |

The same tag again within 1.5 seconds is ignored. A new scan replaces the old one, and a failed scan clears it.

## Without Wi-Fi

- Bad labels, notes and the place left off are saved on the device and sent later. Each has its own ID, so sending twice can't save twice.
- Anything Job Manager refuses stays on screen with the reason.
- Encoder buttons, taking a roll, Send and Finish need a connection.

## Changes in Job Manager

- **Move over** from `feat/rewind-app`: marks, reprint files, rewound rolls, rewinder names, archive rules, and the PC's Reprints screens.
- **New, because the paper is going away:** who has a roll, where they left off, notes on a roll, and how each bad label was replaced.
  The PC shows these too.
- Send and Finish take an ID made on the device. Job Manager also says the oldest app version it accepts.
- `docs/app-api.md` lists every call, with examples.

## Ways to build it

- **One app with two ways to scan (picked).** One install and one set of rules. The app must handle both kinds of input.
- **Two apps.** Each is simpler, but there are two to update and the scan rules exist twice.
- **Typed scans for both,** with DataWedge typing too. Less code, but typed tags can run together, and the old floor page needed tuning
  for that. The Zebra can do better.

Kotlin, Android 8 or later. Installed by copying the APK to each device. The signing key stays out of the repo, and the user keeps a
backup. No sign-in, same as today: names are a record, not proof. **(my calls)**

## Not in the first version

Reading while the roll spins, spotting repeated numbers by itself, recording which spare replaced which label, printing from the app,
automatic updates, iPhone or iPad.

## Must never happen

- A serial is reused, or new serials are taken for a reprint.
- A reprint file holds a label nobody marked, or one replaced from the replacer roll.
- A mark is lost or saved twice.
- A label shows green when Job Manager hasn't checked it.

## Order of work

Each step is its own pull request.

1. **Job Manager:** the changes above, with tests.
2. **Scan check:** a small app that shows only what arrives, run by the user on a Zebra and on a rewinder's device with the fob. If the
   Zebra can't read RFID this way, encoder work stops until we agree another way. The rewinder side can go on.
3. **Rewinder side** of the app, since paper is what it replaces. **(my call)**
4. **Encoder side.**
5. **Trial** on real devices against the demo sandbox, before any real job.

## Testing

Unit tests for the scan rules, saved work and label counting, including every case from the old page's tests. Emulator runs with made-up
scans. Only the user can test the real scanners, the fob and reading one label on a wound roll.

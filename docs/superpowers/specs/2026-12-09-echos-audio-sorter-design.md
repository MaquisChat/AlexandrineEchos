# Alexandrine Echos (audio sorter): design

- **Date:** 2026-12-09
- **Status:** Draft for the owner's review. Nothing here is built yet.
- **Scope of this document:** a small program that sorts a pile of recordings that already exist, and hands the chosen ones to the workbench. Recording is out of scope (the owner uses other parts of the stack for it).
- **Working name:** "Alexandrine Echos", after this repository; "Echos" for short. The owner has not named the app. An earlier conversation called it "AudioSort".
- **The workbench:** the owner's research workbench, which they call "amanuensis". It is the repository `MaquisChat/AlexandrineOxiana`. Everything said about it here was checked by reading its code at commit `264fd93` (2026-11-23), not by running it.
- **The recorder:** `MaquisChat/AlexandrineScrivner`, read at commit `47bb40e`. It is a design only; no recorder exists yet.
- Both of those repositories are public, so a builder can read them at those commits. What Echos needs from them is also written out here, so that nothing has to be guessed without them.
- **How the work is done** is in `AGENTS.md` at the root of this repository. Where the two disagree, this document governs what is built and `AGENTS.md` governs how.

Throughout, **(owner)** marks something the owner said in the design conversation (2026-11-24 to 2026-12-09). Everything else is the author's proposal and can be changed. Section 13 lists every proposal in one table, and section 14 lists what only the owner can answer.

---

## 1. What it is, and why

The owner is a social science researcher. They have a pile of recordings, mostly made on phones, several hours in all, spread over many files with names like `New Recording 12.m4a`. Before any of it goes into the workbench they need to know what each recording is and whether it is worth keeping.

**Echos is a sorting table that sits in front of the workbench.** The owner points it at the pile. It works through the recordings unattended and gives each one a row: when it was recorded, where, what is said in it, and a label. The owner goes down the rows, fixes what is wrong, and ticks the recordings worth keeping. Only the ticked ones are handed to the workbench.

What the owner asked for, in their words:

- **(owner)** "an app to quickly process audio, labeling it with the time and place it was taken, transcribing it, and giving it a label"
- **(owner)** "Make it so the transcription can be pushed out to an api or done locally"
- **(owner)** "web app plus small service", "just for processing already recorded audio", "run on a computer"
- **(owner)** "i want this to be able to process large amounts of audio and label them and choose which to import to the workbench"
- **(owner)** The pile is "from phones mostly and there are multiple hours".
- **(owner)** The label is "[title]-location-date where title would either be produced by a whisper summary of the audio or be user supplied".

**Success looks like:** the owner points Echos at a folder of about two hundred phone recordings and leaves it running. When they come back, every recording has a date, a working transcript and a title. They set the place for groups of rows, correct a few titles, tick forty recordings and press Send. They import the folders Echos wrote into the workbench, and the recordings arrive there with their labels in their titles and with the recording times their files carry. The original files have not been touched, and nothing left the computer that the owner did not send.

## 2. Goals, what is left out, and what must never happen

### Goals

1. **Point at a pile.** The owner chooses a folder. Echos finds every audio file under it and never changes anything in it.
2. **A row per recording**, holding: when it was recorded, where, how long it is, a working transcript, a title, and the label made from those.
3. **Unattended.** Echos works through the whole pile by itself, shows how far it has got, can be paused, and carries on where it stopped after being closed or after a crash.
4. **Transcription on the computer, or through an outside service** **(owner)**. The computer is the default.
5. **Titles written for the owner or typed by the owner** **(owner)**.
6. **Labels in the owner's format**, `Title-Place-Date` **(owner)**.
7. **A table for deciding:** sort, filter, search what was said, listen while reading the transcript, correct any value, and set a value on many rows at once.
8. **Choose and send** **(owner)**: ticked recordings are written to a hand-over folder that the workbench can import as it is today.
9. **Honest values.** Every "when", "where" and title shows where it came from, and a guess looks like a guess.
10. **Usable by keyboard and with a screen reader, in plain words**, as the workbench is.

### Not in this version

- Recording anything **(owner)**.
- Importing into the workbench directly. The owner does the import step in the workbench (section 7.1, approach A). A later version may do it for them.
- Telling speakers apart, translating, and correcting transcripts carefully. Those are the workbench's jobs.
- Trimming, converting or otherwise editing audio.
- Video files. A video found in the pile is listed as left out.
- Recorder session folders (Alexandrine Scrivner): a folder holding a `session.json` whose `format` is `ao-field-session`. One found in the pile is listed as "a recorder session: import the whole folder in the workbench" and left alone. *This changes what the author first told the owner, which was that such a folder would supply the place; see section 13.*
- Turning coordinates into a place name. Coordinates found in a file are shown as numbers and the owner types the name.
- Piles kept in a cloud-drive folder whose files are not downloaded. Echos warns and asks for a local copy.
- More than one person using it, accounts, or reaching it from another computer.
- Windows. It must run on macOS (the owner) and Linux (agents and automated checks).

### What must never happen

These make Echos a failure even if everything else works.

1. **An original changed.** No file in a pile is ever moved, renamed, rewritten or deleted, and nothing is ever written into a pile's folder.
2. **Something sent that the owner did not send.** No audio, transcript, title, place or file name leaves the computer unless the owner switched the outside service on for that pile and confirmed what is sent. With the switch off, Echos makes no network connection at all while it works.
3. **A guess passing as a fact.** A value that Echos worked out is marked with its source. A guessed place never reaches a label or the workbench until the owner confirms it.
4. **The owner's typing overwritten.** A value the owner typed is never replaced by a later automatic pass.
5. **A recording silently dropped.** A file that cannot be read or transcribed stays in the table with the reason.
6. **Invented text passing as speech.** Transcript passages that look invented by the speech model are marked (section 7.3).
7. **A hand-over folder the workbench cannot import.** Compatibility is checked by tests and by the owner's own import, not assumed (section 8.4).
8. **A key in the wrong place.** No key or password is ever written to this repository, a log, an error message, an address, or a hand-over folder.
9. **The service open to others.** It listens only on this computer and refuses any request that does not carry its token.

## 3. Words used in this document

| Word | Meaning |
|---|---|
| Pile | A folder the owner has pointed Echos at, with everything under it. |
| Recording | One audio file in a pile. Two files with the same bytes are one recording. |
| Row | What Echos holds about one recording. |
| Title | A few words saying what the recording is. |
| Label | The recording's name: `Title-Place-Date`. |
| Working transcript | The transcript Echos makes so the owner can decide. It is not the transcript of record; the workbench makes that after import. |
| Outside service | A company's service on the internet that transcribes audio or writes titles. |
| Source | Where a value came from: the file, the file's name, the file's date, a guess, or the owner. |
| Hand-over folder | The folder Echos writes when the owner presses Send. |
| Record file | A file in the hand-over folder that lists everything in it, for a program to read. |

## 4. Constraints

**The owner and how the work gets done**

- The owner has limited coding experience and directs the work. Code is written by agents. So: conventional technology, decision records in `docs/adr/`, and test results reported in plain language, as in the workbench.
- The owner's computer is a Mac. Its model and macOS version are not known (section 14). The workbench's own Mac build is for Apple silicon only, so Apple silicon is assumed.
- Agents work in cloud sessions that cannot see the owner's pile or run the workbench's Mac app. Anything that needs either is checked by the owner from a written checklist.

**The material is sensitive**

- The pile holds interviews and field recordings of people. In the workbench, each project has rules about what may be stored and what may be sent where. A recording in the pile belongs to no project yet, so no project's rules protect it. Echos therefore takes the cautious side by itself: nothing leaves the computer unless switched on, and the owner sees every label before it is sent.
- **The label puts the place in a file name.** The workbench keeps a fieldwork session's place protected (encrypted in encrypted projects). A place written into a file name ends up in the recording's title in the workbench, where it is not protected in that way. The owner needs to know this and may prefer coded places for sensitive work (section 14).

**What phone recordings carry**

- Phones write the recording time into the file, so "when" can usually be read.
- Phones mostly do not write the place into an audio file. The reports found (listed under Sources) say that iPhone Voice Memos keeps the place inside the app, or at most in the recording's name, and that it is missing from the exported file. No official statement was found, so this is likely, not certain. Stage 0 finds out what the owner's own files carry.
- So for most of the pile the place is something the owner types or confirms.

**What the workbench does today** (from its code)

- Its device import takes a folder, walks its subfolders, and picks up files by extension. For audio it accepts `.m4a`, `.wav` and `.mp3` only. Files with other extensions, and names beginning with a dot, are skipped without complaint.
- Each audio file becomes a "field recording" titled `<capture date> <device model> - <file name without extension>`. So a file named with its label carries the label into the workbench.
- The capture time is read from tags inside the file, with ExifTool. It takes the first of these that holds a date: `SubSecDateTimeOriginal`, `DateTimeOriginal`, `SubSecCreateDate`, `CreateDate`, `CreationDate`, `MediaCreateDate`, and as a last resort `ModifyDate`, which it treats as unverified. The offset from UTC comes from `OffsetTimeOriginal`, or else from `CreationDate` when that tag states a zone. It does not use the file's date on disk.
- The date at the front of the title is the first ten characters of that time as the tag gives it. Phone audio usually gives the time in UTC with no zone, so for a recording made near midnight the workbench's date can be a day away from the local day. *Read from the code; not confirmed by running it.*
- Everything in one import can be linked to one fieldwork session, which has a date, a place name and participants, chosen in the workbench at import.
- A file with the same bytes as one already imported is skipped as a duplicate.
- It transcribes on the computer with faster-whisper and marks passages that look invented. It has no outside-service transcription yet; its specification allows one only where a project's rules permit.

**Whisper does not summarise.** The owner asked for a title "produced by a whisper summary". Whisper only writes down what was said. A title needs a second step that reads the transcript (section 7.4).

## 5. How it works for the researcher

### 5.1 Starting

The owner starts Echos with one command (later, a double-click). Their browser opens on a page served from their own computer. The page lists the piles Echos knows, with how far each has got, and **Add a pile**.

Adding a pile means choosing a folder: the page shows the computer's folders to pick from, and a path can be pasted instead.

### 5.2 A first look, before anything is transcribed

Echos looks through the folder and reports, without reading any speech:

```
Pile: Phone recordings 2019-2024

 214 recordings · 6 h 40 min in all · recorded between 2019-03-02 and 2024-08-19
 207 carry a recording time · 7 have only a file date (shown as "unsure")
   3 carry a place · 211 do not
   4 are the same recording twice (kept once)
   2 are video (left out) · 1 could not be read (listed below)
 Kinds: 198 m4a · 11 mp3 · 5 opus (the workbench cannot take opus yet)

 Transcribe on: (•) this computer   ( ) an outside service
 Care:          ( ) quick  (•) balanced  ( ) careful        about 1 h 50 min on this computer
 Recorded in:   time zone [ Europe/Lisbon ▾ ]   Spoken language: [ work it out ▾ ]

                                                                    [ Start ]
```

The time estimate comes from timing a short sample on this computer. The time zone is where the recordings were made; it starts as the computer's own and decides which calendar day a recording belongs to when the file does not say (section 6.1).

### 5.3 The table

Echos works through the pile in the background, shortest recordings first so the table fills quickly. The owner can use the table while it works, pause it, or move a recording to the front.

```
Echos     Pile: Phone recordings 2019-2024     214 recordings · 6 h 40 min · 171 done · working…  [ Pause ]

Show: [all ▾] [any place ▾] [any year ▾] [chosen or not ▾]     Search what was said: [                ]

 [ ]  Recorded            Place                  Length    Title                          Starts with                              Send
 [ ]  2023-05-14 10:42    Lisbon, Alfama         1:02:10   Interview about stall fees     "…so when the market reopened we…"        [x]
 [ ]  2023-05-14 15:07    add a place            0:03:12   Note to self on stall fees     "Remember to ask about the stall fees…"   [ ]
 [ ]  2023-05-15 09:30    Lisbon, Alfama         0:47:55   First visit to the co-op       "Can you tell me how you first came…"     [x]
 [ ]  2022-11-02 (unsure) add a place            0:00:41   No speech                      no speech found                           [ ]
 [ ]  2021-06-30 18:20    Rua Augusta? (name)    0:12:03   waiting to be transcribed                                                [ ]

 With the 0 rows selected: [ Set place… ] [ Set date… ] [ Choose to send ] [ Do not send ]
 2 chosen · 1 h 50 min                                                      [ Send chosen to the workbench… ]
```

- Every column sorts. The filters and the search narrow the rows. Search looks in transcripts, titles, places and original file names.
- A value's source shows beside it when it is not plain fact: `(unsure)` for a date taken from the file's own date, `? (name)` for a place guessed from the file's name.
- The tick boxes on the left select rows for the buttons underneath. The owner can select a range, or everything the filters show, and set one place on all of it. This is how most places get filled in: "everything from 12 to 15 May was in Alfama".
- The tick box on the right is the choice to send.
- Words, never colour or symbols alone, say what state a row is in: waiting, being transcribed, done, could not be read (with the reason), sent on a date.

### 5.4 One recording

Opening a row shows the recording by itself:

```
‹ Back to the pile                                               3 of 214   ‹ previous   next ›

Interview about stall fees-Lisbon, Alfama-2023-05-14                    [x] Send to the workbench

 Title   [ Interview about stall fees          ]  written by this computer    [ Write it again ]
 Place   [ Lisbon, Alfama                      ]  typed by you
 When    [ 2023-05-14 ] [ 10:42 ]  Europe/Lisbon  read from the file
 File    New Recording 12.m4a · 1:02:10 · in Phone recordings 2019-2024/May trip/

 ▶ 00:00 ━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━ 1:02:10      speed [1× ▾]

 00:00  So when the market reopened we had to pay the new fee.
 00:07  Can you say how much that was?
 00:11  ⚠ may not be speech   Thank you for watching.
 00:15  It went from five to twelve a day.
```

- Choosing a transcript line plays the recording from that line. The line being spoken is marked while it plays.
- Passages the checks doubt are marked in words (section 7.3).
- Changing the title, place or date here marks the value as typed by the owner, and the label at the top follows.
- "Write it again" asks for a new title. It is offered only while the title is machine-written.

### 5.5 The outside service

A settings page holds, for transcription and for titles separately: the service's address, its key, the model to ask for, and a **Test** button that says whether the service answers. Keys are kept in the computer's password store, never in a file.

Each pile has a switch for each of the two, off at first. Turning one on shows exactly what will be sent and to whom, and asks the owner to confirm:

```
Send audio from this pile to an outside service?

 What is sent:   each recording's audio, to api.example.com
 What is not:    file names, places, dates, titles
 Echos cannot control what the service keeps. Check its terms and your project's rules first.

                                             [ Keep it on this computer ]   [ Send audio out ]
```

Every row records where its transcript and its title were made: this computer, or the named service and model.

### 5.6 Sending to the workbench

**Send chosen to the workbench…** first shows every label that will be written, for a last look, with anything that needs the owner's eye at the top:

```
Send 40 recordings to the workbench

 Needs a look
   2022-11-02 (unsure)  No speech-2022-11-02                       date is only the file's date; the workbench will show none of its own
   2023-06-01           Voice memo 44-2023-06-01                   no place; title is the old file name
   2023-07-02           Evening at the co-op-Lisbon, Alfama-2023-07-02   the file itself says 2023-07-03; the workbench will show that
   2021-06-30           (cannot be sent) field-clip.opus           the workbench cannot take opus yet

 Ready (37)
   Interview about stall fees-Lisbon, Alfama-2023-05-14
   First visit to the co-op-Lisbon, Alfama-2023-05-15
   …

 Written to:  ~/Alexandrine Echos/To workbench/2026-12-09 1530 hand-over/
                                                          [ Cancel ]   [ Write the folder ]
```

"Needs a look" lists every chosen row where what arrives in the workbench may surprise the owner: a date that is only the file's date; a date or time the owner typed that differs from the one inside the file; a label whose day differs from the day the workbench will show (section 6.1); a title that is still the old file name; no place; and a kind of file the workbench cannot take.

After writing, Echos shows the folder and says what to do next in the workbench, in plain steps. The same steps are in a text file in the folder. Sent rows show "sent on" with the date. Sending again later writes only what has not been sent, unless the owner asks otherwise.

## 6. The rules behind each value

### 6.1 When

Echos takes the recording time from the first of these that gives one:

| Order | Source | Shown as |
|---|---|---|
| 1 | A recording-time tag inside the file | read from the file |
| 2 | A date and time in the file's name (for example `Recording_20230514_104210.m4a`) | from the file's name |
| 3 | The file's own modified date | unsure |
| any | The owner types it | typed by you |

- Times are stored as an instant in UTC with the offset from UTC that applied where the recording was made, as the workbench does.
- Phone files often give the time in UTC with no time zone. The calendar day then depends on where the recording was made. Echos uses the time zone set for the pile (section 5.2) and shows it. Where the file states its own offset, the file wins.
- A date from a file name has no zone either and is read as local time in the pile's zone.
- A reading must agree with the workbench's reading of the same file. This is checked (section 8.4).
- **Echos never changes the time inside a file, so the workbench always shows the file's own time.** Two cases follow. When the owner types a date or time that differs from the file's tag, Echos uses the typed one in the row and the label, and the workbench will still show the file's. When the label's local day differs from the day the workbench takes from the tag (section 4), the two dates sit side by side in the workbench's title. In both cases the Send screen says so before anything is written, and the record file carries both values so that a later importer can use Echos's.

### 6.2 Where

A place is a name, as in the workbench's fieldwork sessions, for example "Lisbon, Alfama". Coordinates are kept as well when a file has them.

| Source | Shown as | Goes into the label? |
|---|---|---|
| A place tag inside the file | read from the file (coordinates) | The coordinates do not. The owner types the name. |
| The file's name, when it is not a recorder's stock name or a date | a guess, with "from the name" | Only after the owner confirms it |
| Something said in the recording (needs a language model, section 7.4) | a guess, with "said in the recording" | Only after the owner confirms it |
| The owner types it, on one row or many | typed by you | Yes |

- Echos remembers every place name the owner has used and offers them while typing, so the same place is spelled the same way each time.
- An unconfirmed guess never enters a label, a hand-over folder or the record file.

### 6.3 The title

- A title is at most about eight words and sixty characters. It says what kind of recording it is and what it is about: "Interview about stall fees", "Note to self on travel dates".
- It never names a person unless the owner typed the name. The language model is told so. Because a model's obedience cannot be guaranteed, the Send screen shows every label before anything is written.
- Titles are written in English whatever language is spoken. *Assumed; section 14.*
- Sources, in the order Echos prefers them: typed by the owner; written by a language model; the original file name. A recording with no speech is titled "No speech".
- **The plain rule gives a stand-in, not a title.** It is the first clear sentence of the transcript, cut at a word boundary, and is shown in the table as "first words" so the owner can recognise the recording. It is in the spoken language and may name a person, so it never enters a label by itself. The owner can accept it as the title, for one row or for many, and it then counts as typed by them.

### 6.4 The label

- The label is `Title-Place-Date` **(owner)**, with the date as year-month-day so that names sort: `Interview about stall fees-Lisbon, Alfama-2023-05-14`.
- With no confirmed place it is `Title-Date`. With no title yet, the original file name stands in for the title.
- The date is the calendar day where the recording was made (section 6.1).
- The label is cleaned for use as a file name by the workbench's own rules (its decision record 0003): Unicode NFC; the characters `< > : " / \ | ? *` and control characters become `-`; runs of spaces collapse; no trailing dots or spaces; Windows reserved names get a `_` prefix. The whole label is at most 150 UTF-8 bytes; when it is longer the title is shortened on a whole character with `…`, never the place or the date.
- Two recordings in one hand-over folder never share a label. When they would, the start time is added (`…-2023-05-14 1042`), and after that ` (2)`.
- The label names the row in Echos and the copy sent to the workbench. The original file keeps its name.

## 7. How it is built

### 7.1 Approaches considered

**A. A stand-alone sorter that hands over a folder. Chosen.** Echos does everything itself and writes a folder the workbench imports with what it has today. Nothing in the workbench changes. The owner does the import step, and types the place into the workbench's fieldwork session. The working transcript does not arrive in the workbench yet; it travels in the record file so that it can later.

**B. A sorter that drives the workbench directly.** The same sorter, but Send talks to the workbench's own service: it creates the fieldwork session with its place and imports the recordings into a chosen project in one step. Smoother for the owner. But it needs new work inside the workbench, whose import is governed and audited and still changing, and Echos would then break whenever the workbench's internals change. Kept as a later step: everything built for A is still needed for B.

**C. A sorting screen inside the workbench.** Dropped. Everything in the pile would have to enter a library before the owner had decided to keep it, which is the opposite of sorting first. The owner also asked for a separate small app.

*The author recommended A with B later. The owner then asked for this write-up without choosing in so many words, so A is recorded as the author's call for the owner to confirm (section 14).*

**For titles**, three ways were considered: a language model on the computer, a language model at an outside service, and a plain rule with no model. All three are built, behind one switch, because each covers a case the others cannot: the plain rule always works but gives only a stand-in (section 6.3), the outside model is the best, and the local model is the best that stays on the computer.

### 7.2 The parts

One program runs on the owner's computer and serves one page to their browser.

| Part | What it does | Written in |
|---|---|---|
| The service | Finds files, reads their tags, queues the work, transcribes, writes titles, keeps the rows, writes hand-over folders, answers the page | Python |
| The page | The screens in section 5. It only ever talks to the service. | TypeScript and React |
| The format | The record file's definition (a JSON Schema) and one complete example hand-over folder | JSON |

Technical choices. These are the author's and can be replaced with a decision record:

- **Service:** Python 3.12 or later, FastAPI, SQLite for the rows (with its full-text search for "what was said"), and `uv` with a lock file for the Python environment. The workbench's Node service layer is left out: this program is small, and the speech libraries are Python.
- **Page:** TypeScript in strict mode, React, Vite, Vitest for unit tests, Playwright for tests that drive the real page. pnpm and Node 22, as in the workbench. Colours and typeface follow the workbench's theme (its `packages/ui/src/theme/tokens.css`), copied once the licence is chosen; plain defaults until then.
- **Every dependency is pinned to an exact version.**
- **Repository layout:** `service/`, `web/`, `format/`, `docs/adr/`, `docs/superpowers/`, and a root `package.json` whose scripts are the only commands anyone needs (`AGENTS.md` lists them).

The service is built around four small seams, each with a real part and a stand-in for tests:

| Seam | Takes | Gives | Real parts | For tests |
|---|---|---|---|---|
| Tag reader | a file | candidates for "when" and "where", each with its source | one reader | files the tests make themselves |
| Transcriber | a file, a language hint | the language and timed segments, each with its marks, and where it was made | on this computer; outside service | a scripted stand-in |
| Title writer | a transcript | a title, or from the plain rule a stand-in (section 6.3), and where it was made | plain rule; local model; outside service | a scripted fake |
| Hand-over writer | the chosen rows, a destination | a hand-over folder | one writer | the checker in 8.4 |

### 7.3 Transcription

**On this computer.** faster-whisper, as in the workbench's media worker, starting from the versions it pins (faster-whisper 1.2.1 with PyAV 18.1.0). Speech is found first with voice-activity detection, so silence is not transcribed.

| Care | Model | For |
|---|---|---|
| Quick | `tiny` | A first idea of what is there |
| Balanced (default) | `small` | Deciding what to keep |
| Careful | `medium` | Hard audio, or languages the smaller models handle badly |

- A model is a download of some hundreds of megabytes, fetched once, on first use, after the owner agrees. It is pinned to an exact revision and checked against a known hash, as the workbench does. After that, transcribing on the computer uses no network.
- One transcription runs at a time and uses every core.
- **Marks on doubtful passages** use the workbench's rules (its `hallucination.py`), so the two programs agree: *low confidence* (average log-probability below -1.0); *no speech* (no-speech probability above 0.6, with text); *repetition* (compression ratio above 2.4, or the same text in three or more segments in a row); *outside speech* (less than 20% of the segment overlaps detected speech); *stock phrase* (a known filler such as "Thank you for watching", only when the segment is also *no speech* or *outside speech*). The stock-phrase mark is left out until the licence is chosen, because its list of phrases would be copied from the workbench (section 9).

**Through an outside service.** One adapter for the common transcription interface (a file upload to `/v1/audio/transcriptions`, as OpenAI, Groq and several self-hosted servers offer), so the owner chooses the provider by its address and key.

- The upload is named `audio` plus its extension, never the original file name or the label.
- A recording larger than the service accepts is cut at pauses, sent in parts and joined, with every time kept on the original's clock.
- Where the service does not return the numbers the marks need, the passage is shown as "not checked", never as clean.
- A failed or refused request is retried a few times with a pause, then the row says why it could not be done. Echos never falls back from this computer to the outside service, or the other way, by itself.

### 7.4 Titles and place guesses

| Way | Needs | Notes |
|---|---|---|
| Plain rule | nothing | Always available. Gives a stand-in, not a title (section 6.3). All there is until stage 3. |
| A language model on this computer | A local model server the owner installs (for example Ollama), reached at an address on this computer through the common chat interface | Echos does not bundle a model. If no server answers, the plain rule is used and the row says so. |
| A language model at an outside service | A key | First adapter: Claude, through Anthropic's API, as in the owner's other project. The model is a setting. Its default is chosen when the adapter is written, from the provider's current list; a small, inexpensive model is likely enough for titles. |

- The model receives the transcript text and the instructions in 6.3. It does not receive file names, places or dates.
- The same call may return a place it heard mentioned, which becomes a guess (section 6.2).
- Model names and interfaces change. Whoever writes an adapter reads the provider's current documentation first.

### 7.5 Safety of the service

- It listens on `127.0.0.1` only.
- A fresh random token is made at each start. Every request must carry it, and the service also refuses requests whose `Host` is not this computer and requests from other web origins. Without this, any web page open in the owner's browser could read their transcripts. How the page receives the token is for the builder to settle in a decision record; the token must not appear in a log.
- Echos keeps its own data in one folder of its own (proposed: `~/Alexandrine Echos/`, with the rows and transcripts under `data/` and hand-over folders under `To workbench/`). It is never inside a pile. The settings page shows where it is, and each pile has "Forget this pile", which deletes its rows and transcripts and nothing else.
- Logs record what happened and to which row, never what was said, a title, a place or a file name.

### 7.6 Keeping track of files

- A recording is identified by the SHA-256 of its bytes. A file that is moved or renamed inside the pile is still the same row. The same bytes found twice are one row, with the other locations noted.
- "Look again" finds files added since the last look. A file that has gone is marked missing; its row and transcript are kept.
- Work is saved as it is done. After a crash or a restart, a recording that was being transcribed starts again and everything finished stays finished.
- The store keeps each transcript as its own record, with where and how it was made, and marks one per recording as the current one. The screens show only the current one.

### 7.7 Doing work again

- **Echos never redoes finished work by itself.** Changing a pile's settings (care, language, the outside-service switches) affects only recordings not yet done.
- **Transcribe again** is a button for one row or for the selected rows. It uses the pile's settings as they are now, asks first, and the new transcript becomes the current one.
- A machine-written title is replaced only by **Write it again**, for one row or for the selected rows. When a transcript is redone, a title written from the earlier one is marked as such and left alone.
- When written titles arrive in stage 3, rows that already exist keep what they have until the owner asks for titles on them.
- Nothing typed or accepted by the owner is ever replaced by any of this.

## 8. The hand-over folder

This is the contract between Echos and the workbench. **It is defined in this repository**; the workbench reads it.

### 8.1 Layout

```
To workbench/
  2026-12-09 1530 hand-over [k3f9]/
    READ ME FIRST.txt             what to do next in the workbench, in plain steps
    echos-handover.json           the record file
    for the workbench/
      2023-05-14 Lisbon, Alfama/                                    one folder per day and place
        Interview about stall fees-Lisbon, Alfama-2023-05-14.m4a
        Note to self on stall fees-Lisbon, Alfama-2023-05-14.m4a
      2023-05-15 Lisbon, Alfama/
        First visit to the co-op-Lisbon, Alfama-2023-05-15.m4a
      2023-06-01 no place/
        Voice memo 44-2023-06-01.m4a
    working transcripts/           for people to read; not for import
      Interview about stall fees-Lisbon, Alfama-2023-05-14.txt
```

**Rules**

- **Each audio file is a copy with exactly the same bytes as the original**, under a new name. The tags inside it are therefore untouched, the workbench reads the same recording time, and its check for duplicates still works. Copies are real files, not links.
- **Each copy's file date is set to the recording time Echos holds**, so the folder sorts by recording time in a file manager. This does not change the bytes. The workbench does not read the file's date: a recording with no time tag inside it arrives there with no capture time, and the date in its label is then the only date the workbench shows. The Send screen says so for those rows.
- **The folders under `for the workbench/` hold audio files and nothing else**, so that no import route can mistake another file for something to import. (The workbench's watched-folder route, for one, reads a `.json` file with the same name as an item as that item's reference details.) Each such folder is one day in one place, so the owner can import it as one fieldwork session. Its name shows the date and place to type.
- Folder and file names follow the cleaning rules in 6.4. No name begins with a dot.
- Only `.m4a`, `.wav` and `.mp3` are written, because those are what the workbench takes. A chosen recording of another kind is listed on the Send screen and in the record file as not sent, with the reason.
- All paths in the record file are relative to the hand-over folder and use forward slashes. Ids are UUIDv7. Instants are UTC, ISO 8601, with milliseconds and `Z`. Hashes are SHA-256 in lower-case hex. These are the workbench's conventions.

### 8.2 The record file, in outline

```json
{
  "format": "ao-echos-handover",
  "version": 1,
  "id": "…",
  "createdAt": "2026-12-09T15:30:02.120Z",
  "app": { "name": "Alexandrine Echos", "version": "…" },
  "groups": [
    { "folder": "for the workbench/2023-05-14 Lisbon, Alfama", "date": "2023-05-14", "place": "Lisbon, Alfama" }
  ],
  "recordings": [
    {
      "id": "…",
      "file": "for the workbench/2023-05-14 Lisbon, Alfama/Interview about stall fees-Lisbon, Alfama-2023-05-14.m4a",
      "sha256": "…",
      "originalName": "New Recording 12.m4a",
      "label": "Interview about stall fees-Lisbon, Alfama-2023-05-14",
      "durationMs": 3730000,
      "title": { "text": "Interview about stall fees", "source": "model", "madeBy": { "where": "this-computer", "model": "…" } },
      "recordedAt": { "at": "2023-05-14T09:42:10.000Z", "utcOffset": "+01:00", "timeZone": "Europe/Lisbon", "source": "file-tag", "inFile": "2023-05-14T09:42:10.000Z" },
      "place": { "name": "Lisbon, Alfama", "source": "typed", "lat": null, "lon": null },
      "transcript": {
        "file": "working transcripts/Interview about stall fees-Lisbon, Alfama-2023-05-14.txt",
        "language": "pt",
        "madeBy": { "where": "outside-service", "service": "api.example.com", "model": "…" },
        "checked": true,
        "segments": [ { "startMs": 0, "endMs": 6500, "text": "…", "flags": [] } ]
      }
    }
  ],
  "notSent": [
    { "originalName": "field-clip.opus", "sha256": "…", "reason": "unsupported-kind" }
  ]
}
```

- `source` is one of `file-tag`, `file-name`, `file-date`, `typed`, `model`, `original-name`. Guesses and stand-ins that the owner did not confirm are not written.
- `recordedAt.at` is the time Echos holds. `inFile` is the time the file's own tag gives, when it has one; the two differ when the owner typed a correction.
- `originalName` is the file's name only, never its path.
- The record file holds transcripts, so it is as sensitive as the recordings. It stays on the owner's disk beside them.

**One definition.** The format is written down once, as a JSON Schema in `format/`, with one complete example hand-over folder kept as a test fixture whose audio is made by a script (tones, not speech). Echos's tests check that what it writes matches the schema. A later workbench importer takes a pinned copy of the schema and the example. This is the pattern the recorder's design uses for its session folder.

### 8.3 What the owner does in the workbench

For each folder under `for the workbench/`: import it as a folder of device media, choose or create the fieldwork session, and type the place shown in the folder's name. The recordings arrive titled with their labels. The workbench then makes its own transcript of each when asked.

### 8.4 How compatibility is kept, not assumed

- **A hand-over checker** in this repository reads a hand-over folder and verifies it: the record file matches the schema; every listed file exists with the stated hash; each copy has the same bytes as its original; the import folders hold only `.m4a`, `.wav` and `.mp3`; no name breaks the naming rules; no two labels collide. It runs against the example folder in the tests and can be run by the owner against a real one.
- **Time readings are compared.** For the test files, the time Echos reads from a tag must equal the time the workbench's reader (ExifTool) gives, using the tag order in section 4. The day the workbench will show is worked out the same way, so that the Send screen's warning (section 6.1) is tested too.
- **Each stage's owner checklist ends with a real import**: the owner imports a hand-over folder into the workbench and compares what arrives with what Echos showed.
- The workbench facts in section 4 are pinned to the commit they were read at. When the workbench's import changes, the checker's rules are reviewed.

## 9. Constraints that bind the build

- **Tests first.** No behaviour is written before a test that fails without it.
- **Tests never use the network, a real key or a real recording.** The transcriber and the title writer have scripted stand-ins. Audio for tests is made by the tests. One slow test, run only on request, downloads the smallest speech model and transcribes a short clip that the repository is licensed to hold.
- **No real recording, transcript, label, place or key is ever committed**, or pasted into an agent's session. The one thing from a real pile that may be shown to an agent is the counts-only report from stage 0.
- **The rules in section 2 ("what must never happen") each have at least one test** that would fail if the rule were broken. For rule 2 that means a test that runs a whole pile with the outside service off and fails on any attempt to open a network connection.
- Text from files, transcripts and services is shown as text, never as HTML.
- Everything is reachable from the keyboard; text size follows the browser's; colour is never the only carrier of meaning.
- No secret in an address, a log or an error.
- Dependencies are pinned exactly.
- **Nothing is copied from the workbench until this repository's licence is chosen** (section 14, question 6), because the workbench is under the AGPL. Until then: the marks on doubtful passages are written fresh from the numbers in 7.3, without the stock-phrase mark; the naming rules and their tests are written fresh from 6.4; the page uses plain default colours and type.

## 10. Testing

- **Unit tests:** the label rules, including the workbench's naming cases; the order of sources for "when" and "where"; time zones and the calendar day; file-name date patterns; the doubtful-passage marks; the plain-rule stand-in; the store, including restart in the middle of work; duplicates and moved files.
- **The format:** the record file against its schema; the checker against the example folder and against deliberately broken copies of it.
- **The service as a whole,** with the stand-ins: a pile from first look to hand-over folder.
- **The page,** driven by Playwright against the real service with the stand-ins: every screen in section 5, by keyboard.
- **The owner's checklist** at the end of each stage, in plain language: what to do on the Mac with a real pile, and what to compare.
- **A plain-language report** of all test results: one Markdown file that names each area of the program in ordinary words and says how many of its checks passed and failed, and which failed, so that the owner can read it without knowing the code.

## 11. Stages

Each stage ends with something the owner can use. A plan is written for a stage before it is built (see `AGENTS.md`). Send comes before written titles because the hand-over to the workbench is the part most likely to hold a surprise, and it is better met early. Until stage 3 the owner types titles or accepts the stand-ins. The owner can ask for stages 2 and 3 to be swapped.

0. **Ground, and a first look.** The repository is set up so that every command in `AGENTS.md` works and the checks run automatically. Then one small tool: `echos look <folder>`, which prints the first-look report of section 5.2 for any folder, as counts only. It adds, for the builder: which time and place tags the files carry, and the *shapes* of the file names (letters as `a`, digits as `9`, so no word from a real name appears). The owner runs it on the real pile and passes the report back. What it shows settles the tag-reading and file-name rules, and is written into a decision record.
1. **The sorting table.** Piles; the first look; "when" from files; transcription on this computer with the marks; the table; the single-recording screen with player and transcript; typed titles, places and dates; setting many rows at once; "first words" stand-ins and accepting them; labels; search; transcribing again on request; pause, resume and restart.
2. **Send to the workbench.** Choosing; the Send screen; the hand-over folder, record file, schema, example folder and checker; "sent on"; the owner's first real import.
3. **The outside service and written titles.** Settings and keys; transcription through an outside service, including cutting long recordings; titles from a language model, local or outside; place guesses from speech; the switches and their confirmations; the record of where each thing was made.
4. **Later pieces, in an order to agree:** copies converted to `.m4a` for kinds the workbench cannot take; place names from coordinates, without the network; recorder session folders; piles in cloud-drive folders; approach B.

## 12. Left to the builder

- How the page receives the service's token (7.5), within the rule that it never reaches a log.
- The library used to read tags, within the rule that readings agree with the workbench's (6.1, 8.4). PyAV is already present and is the first thing to try.
- The list of file-name date patterns and recorder stock names, from what stage 0 finds.
- How the owner starts Echos, and later a double-click way to do it.
- The folder picker's limits (which folders it shows).
- How long recordings are cut for an outside service, within 7.3.
- The exact wording of every message, in the workbench's plain style.
- The exact size limits: longest title, how many rows the table shows at once.
- Where Echos keeps its data, within 7.5.
- Whether to run the workbench's own importer against the example hand-over folder in an automated test.
- Dark appearance, following normal practice.

## 13. Decisions and proposals at a glance

| Topic | Choice | Whose |
|---|---|---|
| What it is | A tool to process a large amount of existing audio, label it, and choose what to import to the workbench | Owner |
| Shape | A web app with a small service, run on a computer | Owner |
| Recording | Not part of this; other parts of the stack record | Owner |
| The pile | Mostly from phones; several hours | Owner |
| Transcription | On the computer, or pushed out to an outside service | Owner |
| Label | `Title-Place-Date`; title from a summary of the audio or typed | Owner |
| Where it lives | This repository, `MaquisChat/AlexandrineEchos`, set up so any agent can build it | Owner |
| Approach | A: stand-alone, hands over a folder; B later | Proposed; recommended to the owner, not explicitly chosen |
| Originals | Only ever read | Proposed; told to the owner, not contested |
| Working transcript | For deciding; the workbench still makes its own | Proposed; told to the owner, not contested |
| Outside service | Off until switched on per pile, with a confirmation | Proposed; told to the owner, not contested |
| Default | The computer transcribes; the outside service is an extra | Proposed; told to the owner, not contested |
| "When" and "where" | Best source available, source always shown; place mostly typed, on many rows at once | Proposed; told to the owner, not contested |
| Label details | Date as year-month-day; `Title-Date` when no place; start time added on a clash; typed titles win; names the copy, not the original | Proposed; told to the owner, not contested |
| Titles need a second step | Whisper cannot summarise; a language model writes the title, or the owner types it | Fact; told to the owner |
| Recorder session folders | Left alone in this version | Proposed; **differs from what the owner was first told** |
| Guesses | Never enter a label or a hand-over until confirmed | Proposed |
| Plain-rule titles | Stand-ins only; they enter a label only once the owner accepts them | Proposed |
| Times that differ from the file's | Echos never rewrites a file's time; the workbench shows the file's own, and the Send screen warns | Proposed |
| Doing work again | Only when the owner asks; settings changes affect only work not yet done | Proposed |
| Copying from the workbench | Nothing until the licence is chosen | Proposed |
| Order of stages | Send before written titles | Proposed |
| Titles | English; no personal names unless typed | Proposed |
| Care levels | Quick, balanced, careful; balanced by default | Proposed |
| Title model | Plain rule first; local model server; Claude as the first outside adapter | Proposed |
| Technology | Python service, TypeScript and React page, SQLite | Proposed |
| Hand-over folder | Same-bytes copies named by label, one folder per day and place, a record file beside them | Proposed |
| Kinds the workbench cannot take | Sorted and transcribed, but not sent, in this version | Proposed |
| First stage | A counts-only look at the owner's real pile | Proposed |

## 14. Open questions for the owner

1. **Approach.** Is A right: Echos writes a folder and you import it in the workbench yourself, with driving the workbench directly left for later?
2. **Languages.** What languages are spoken in the pile, and should titles be in English? This decides the default speech model: the smaller ones are much weaker outside the major languages.
3. **Your Mac.** Apple silicon or Intel, and which macOS? This decides how long transcription takes on it and whether a language model can run on it. The recorder's design asks the same question.
4. **The outside service.** Which services, if any, do your ethics approval and data plans let you send recordings to? Do you have accounts with a transcription service and with a language-model service?
5. **Places in file names.** The label puts the place into the file's name and so into the workbench's title, where it is not protected as a fieldwork session's place is. Is that acceptable, or should sensitive piles use coded places?
6. **Licence.** The workbench is under the GNU Affero General Public License, version 3 or later. Should Echos be the same? It must be, if any of the workbench's code is copied in, such as its list of stock phrases or its colours. Until you choose, nothing is copied and those two things are left out.
7. **Names.** Is "Alexandrine Echos" the app's name? And what should happen to the earlier repository, `MaquisChat/AlexandrineAudioSort`, which holds one placeholder file?

Assumed unless you say otherwise:

- A kind of file the workbench cannot take is sorted but not sent, and converting comes later.
- Recorder session folders are left alone.
- Echos keeps its own data in `~/Alexandrine Echos/`.
- The shortest recordings are transcribed first.
- Sending comes before written titles; until then you type titles or accept the "first words".
- Echos never rewrites the time inside a file. Where your correction or the local day differs from the file's own time, the workbench shows the file's and Echos warns you before sending.

## Sources consulted

On what phone recordings carry (user reports; no official statement found):

- "Voice Memos not uploading location/time/data", iNaturalist forum: https://forum.inaturalist.org/t/voice-memos-not-uploading-location-time-data/49151
- "What metadata, if any, is read from audio files?", iNaturalist forum: https://forum.inaturalist.org/t/what-metadata-if-any-is-read-from-audio-files/3585
- "Voice Memos not recording location", Apple Community: https://discussions.apple.com/thread/255496258
- A script for exporting Google Recorder recordings with their details: https://gist.github.com/zsarge/175ec7ea6513b62c7e9b8acfac1d705f

In the workbench (`MaquisChat/AlexandrineOxiana` at `264fd93`): `packages/library/src/import/device.ts`, `packages/library/src/import/sidecar.ts`, `packages/library/src/extract/exif.ts`, `packages/library/src/repo/fieldwork.ts`, `services/media-worker/` (its README, `transcribe.py`, `hallucination.py`, `pyproject.toml`), `docs/adr/0001` to `0003`, and its design in `docs/superpowers/specs/`.

In the recorder (`MaquisChat/AlexandrineScrivner` at `47bb40e`): `docs/superpowers/specs/2026-11-23-field-notebook-recorder-design.md`.

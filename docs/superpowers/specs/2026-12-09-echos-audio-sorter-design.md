# Alexandrine Echos (audio sorter): design

- **Date:** 2026-12-09
- **Status:** Approved by the owner on 2026-12-09, with their answers recorded in section 14. The one exception is the last table of section 13: those proposals were written after the owner's answers, and the owner has not yet seen them. Nothing here is built yet.
- **Scope of this document:** a small program that sorts a pile of recordings that already exist, and hands the chosen ones to the workbench. Recording is out of scope (the owner uses other parts of the stack for it).
- **Name:** "Alexandrine Echos" **(owner)**, "Echos" for short. It lives in the repository of the same name, `MaquisChat/AlexandrineEchos`.
- **Licence:** GNU Affero General Public License, version 3 or later **(owner)**, the same as the workbench.
- **The workbench:** the owner's research workbench, which they call "amanuensis". It is the repository `MaquisChat/AlexandrineOxiana`. Everything said about it here was checked by reading its code at commit `264fd93` (2026-11-23), not by running it.
- **The recorder:** `MaquisChat/AlexandrineScrivner`, read at commit `47bb40e`. It is a design only; no recorder exists yet.
- Both of those repositories are public, so a builder can read them at those commits. What Echos needs from them is also written out here, so that nothing has to be guessed without them.
- **How the work is done** is in `AGENTS.md` at the root of this repository. Where the two disagree, this document governs what is built and `AGENTS.md` governs how.

Throughout, **(owner)** marks something the owner said in the design conversation (2026-11-24 to 2026-12-09). Everything else is the author's proposal. The owner read the proposals of the first draft and accepted them as a whole ("this sounds fine"); they can still be changed on the owner's word. Section 13 lists every decision; its last table holds the proposals the owner has not yet seen. Section 14 records the owner's answers and what is still open. `docs/HANDOFF.md` is the short brief for whoever builds this.

---

## 1. What it is, and why

The owner is a social science researcher. They have a pile of recordings, mostly made on phones, several hours in all, in Kazakh, Russian and English **(owner)**, spread over many files with names like `New Recording 12.m4a`. Before any of it goes into the workbench they need to know what each recording is and whether it is worth keeping.

**Echos is a sorting table that sits in front of the workbench.** The owner points it at the pile. It works through the recordings unattended and gives each one a row: when it was recorded, where, what is said in it, and a label. The owner goes down the rows, fixes what is wrong, and ticks the recordings worth keeping. Only the ticked ones are handed to the workbench.

What the owner asked for, in their words:

- **(owner)** "an app to quickly process audio, labeling it with the time and place it was taken, transcribing it, and giving it a label"
- **(owner)** "Make it so the transcription can be pushed out to an api or done locally"
- **(owner)** "web app plus small service", "just for processing already recorded audio", "run on a computer"
- **(owner)** "i want this to be able to process large amounts of audio and label them and choose which to import to the workbench"
- **(owner)** The pile is "from phones mostly and there are multiple hours".
- **(owner)** The label is "[title]-location-date where title would either be produced by a whisper summary of the audio or be user supplied".
- **(owner)** The languages spoken are "english Kazakh Russian". Asked later whether people switch between Kazakh and Russian inside one recording: "yes".
- **(owner)** The computers are "intel macs, m3 macbook to start".
- **(owner)** "whisper locally for now, suggest other apis that could work, prioritizing security."
- **(owner)** On places in labels: "ask before applying place names and allow for the elimination of place names or else the substitution of code names".

**Success looks like:** on their M3 MacBook, the owner points Echos at a folder of about two hundred phone recordings in Kazakh, Russian and English, and leaves it running. When they come back, every recording has a date, a working transcript in the language spoken, and a title or its first words. They set the place for groups of rows. Echos asks how places should appear in labels, and they choose code names. They correct a few titles, tick forty recordings and press Send. They import the folders Echos wrote into the workbench, and the recordings arrive there with their labels in their titles and with the recording times their files carry. The original files have not been touched, nothing left the computer, and no real place name is in any file name.

## 2. Goals, what is left out, and what must never happen

### Goals

1. **Point at a pile.** The owner chooses a folder. Echos finds every audio file under it and never changes anything in it.
2. **A row per recording**, holding: when it was recorded, where, how long it is, a working transcript, a title, and the label made from those.
3. **Unattended.** Echos works through the whole pile by itself, shows how far it has got, can be paused, and carries on where it stopped after being closed or after a crash.
4. **Transcription on the computer, or through an outside service** **(owner)**. The computer is the default, and for now the only way in use **(owner)**: no outside service is set up until the owner names one (section 7.8).
5. **Titles written for the owner or typed by the owner** **(owner)**.
6. **Labels in the owner's format**, `Title-Place-Date` **(owner)**, with the place only as the owner allows: Echos asks before a place name goes into a label, and the owner can leave places out or use code names in their stead **(owner)**.
7. **A table for deciding:** sort, filter, search what was said, listen while reading the transcript, correct any value, and set a value on many rows at once.
8. **Choose and send** **(owner)**: ticked recordings are written to a hand-over folder that the workbench can import as it is today.
9. **Honest values.** Every "when", "where" and title shows where it came from, and a guess looks like a guess.
10. **Usable by keyboard and with a screen reader, in plain words**, as the workbench is.
11. **Kazakh, Russian and English** **(owner)**, in Cyrillic and Latin letters: in transcripts, titles, places, labels, file names and search.
12. **Runs on the owner's Macs:** an M3 MacBook first, then Intel Macs **(owner)**.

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
- Removing a place that is spoken in a recording or written in a transcript. Echos warns where it can (section 6.5).
- Encrypting its own store. Echos relies on the Mac's disk encryption (section 7.5).
- Windows. It must run on macOS (the owner's M3 MacBook first, then their Intel Macs) and Linux (agents and automated checks).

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
10. **A real place where the owner asked for none, or for a code name.** When a hand-over uses code names or no place, no real place name the owner has entered appears as the place in any label, folder name or file name that Echos writes, or in the place fields of the record file. A recording whose title holds such a name is held back until the owner changes the title or says to send it as it is (section 6.5). The key that links code names to real places stays in Echos's own store unless the owner saves it somewhere themselves.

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
| Places in labels | A pile's setting, asked of the owner: real names, code names, or no place. |
| Code name | A name that stands in for a place in labels, such as "Place 03". |
| Place key | The list that says which code name stands for which real place. It stays in Echos's own store. |
| Hand-over folder | The folder Echos writes when the owner presses Send. |
| Record file | A file in the hand-over folder that lists everything in it, for a program to read. |

## 4. Constraints

**The owner and how the work gets done**

- The owner has limited coding experience and directs the work. Code is written by agents. So: conventional technology, decision records in `docs/adr/`, and test results reported in plain language, as in the workbench.
- The owner's computers are Macs: **an M3 MacBook to start with, and Intel Macs after it (owner)**. Their macOS versions are not known. The published builds of the speech libraries set a floor (section 7.3): macOS 14 or later on Apple silicon, which every M3 MacBook has, and macOS 13 or later on Intel. An Intel Mac that cannot run macOS 13 cannot transcribe on itself as designed. The workbench's own Mac app is for Apple silicon only and needs macOS 15, so the import at the end happens on the M3.
- Agents work in cloud sessions that cannot see the owner's pile or run the workbench's Mac app. Anything that needs either is checked by the owner from a written checklist.

**The material is sensitive**

- The pile holds interviews and field recordings of people. In the workbench, each project has rules about what may be stored and what may be sent where. A recording in the pile belongs to no project yet, so no project's rules protect it. Echos therefore takes the cautious side by itself: nothing leaves the computer unless switched on, and the owner sees every label before it is sent.
- **The label puts the place in a file name.** The workbench keeps a fieldwork session's place protected (encrypted in encrypted projects). A place written into a file name ends up in the recording's title in the workbench, where it is not protected in that way. **So Echos asks before any place name goes into a label, and the owner can leave places out or use code names (owner; section 6.5).**
- Echos's own store holds transcripts and real place names in plain form. It is protected by the Mac's disk encryption (FileVault) and by nothing else, and Echos says so when it starts for the first time (section 7.5).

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

**The languages: Kazakh, Russian and English (owner)**

- Whisper as published is good at English and Russian, and poor at Kazakh. Its makers trained it on 12 hours of Kazakh speech against 9,761 hours of Russian. On read speech, the share of words it gets wrong in Kazakh runs from more than all of them for the smallest models, through about half for `medium`, to about a third for the largest. (The fast "turbo" model does better than that on read speech, about a fifth, and worst of all on unscripted speech.) For Russian the same run is from about a third down to about one word in twenty.
- On unscripted Kazakh (podcasts, talk shows) the largest model gets about two words in three wrong, and the fast "turbo" model writes nonsense.
- Versions of Whisper tuned on Kazakh speech are published under open licences and do far better: between one word in ten and one in five wrong in an independent test that included podcasts. They run on the computer in the same way.
- **No published test covers phone recordings, or speech that moves between Kazakh and Russian.** How well any of this does on the owner's pile is known only when the owner tries it (stage 1).
- **Speakers in the pile do switch between Kazakh and Russian inside one recording (owner).** So a mixed recording is an ordinary case here, not an exception (section 7.3).
- The sources for these figures are listed at the end of this document.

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
 201 carry a recording time · 6 have a date in their name · 7 have only a file date (shown as "unsure")
   3 carry a place · 211 do not
   4 are the same recording twice (kept once)
   2 are video (left out) · 1 could not be read (listed below)
 Kinds: 198 m4a · 11 mp3 · 5 opus (the workbench cannot take opus yet)

 Transcribe on: (•) this computer   ( ) an outside service (none is set up)
 Care:          ( ) quick  (•) balanced  ( ) careful        about 1 h 50 min on this computer
 Recorded in:   time zone [ Europe/Lisbon ▾ ]
 Spoken here:   [x] Kazakh   [x] Russian   [x] English   [ add another… ]

                                                                    [ Start ]
```

"Spoken here" is the list of languages in the pile. Echos works out each recording's language from among the ones ticked, and nothing else (section 7.3). The time estimate comes from timing a short sample on this computer. The time zone is where the recordings were made; it starts as the computer's own and decides which calendar day a recording belongs to when the file does not say (section 6.1).

### 5.3 The table

Echos works through the pile in the background, shortest recordings first so the table fills quickly. The owner can use the table while it works, pause it, or move a recording to the front.

```
Echos     Pile: Phone recordings 2019-2024     214 recordings · 6 h 40 min · 171 done · working…  [ Pause ]

Show: [all ▾] [any place ▾] [any year ▾] [any language ▾] [chosen or not ▾]   Search what was said: [           ]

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
- The Place column shows the real name, because the screen is the owner's own. When the pile's labels use code names, the code name shows beside it (`Lisbon, Alfama → Place 03`) and the label uses the code name only. The sketches in 5.3 and 5.4 show a pile set to real names; the one in 5.6 shows code names.
- Each row knows its spoken language, and the filters include it.
- Titles, places and search work in Cyrillic and Latin letters alike. Search finds whole words and the beginnings of words; it does not know that two forms of a Russian or Kazakh word are the same word.
- Words, never colour or symbols alone, say what state a row is in: waiting, being transcribed, done, could not be read (with the reason), sent on a date.

### 5.4 One recording

Opening a row shows the recording by itself:

```
‹ Back to the pile                                               3 of 214   ‹ previous   next ›

Interview about stall fees-Lisbon, Alfama-2023-05-14                    [x] Send to the workbench

 Title   [ Interview about stall fees          ]  written by this computer    [ Write it again ]
 Place   [ Lisbon, Alfama                      ]  typed by you
 When    [ 2023-05-14 ] [ 10:42 ]  Europe/Lisbon  read from the file
 Spoken  [ English ▾ ]  worked out by this computer                  [ Transcribe again ]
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
- "Spoken" is the recording's language: one of the pile's languages, or "Kazakh and Russian" for a recording that moves between them. Changing it and choosing "Transcribe again" makes a new transcript (section 7.7).

### 5.5 The outside service

**For now no outside service is set up (owner).** This screen arrives in stage 4. Until then Echos has no way to send anything anywhere.

A settings page holds, for transcription (and for titles, if an outside title writer is ever added): the service's address, its key, the model to ask for, and a **Test** button that says whether the service answers. Keys are kept in the computer's password store, never in a file.

Each pile has its own switch, off at first. Turning it on shows exactly what will be sent and to whom, and asks the owner to confirm:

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

 Places in labels for this hand-over:   ( ) real names   (•) code names   ( ) no place
 Include the working transcripts:       [x]   they may name places and people

 Needs a look
   2022-11-02 (unsure)  No speech-2022-11-02                        date is only the file's date; the workbench will show none of its own
   2023-06-01           Voice memo 44-2023-06-01                    no place; title is the old file name
   2023-07-02           Evening at the co-op-Place 03-2023-07-02    the file itself says 2023-07-03; the workbench will show that
   2023-05-15           (held back) First visit to Alfama           the title names a place you asked to keep out   [ change the title ]  [ send as it is ]
   2021-06-30           (cannot be sent) field-clip.opus            the workbench cannot take opus yet

 Ready (35)
   Interview about stall fees-Place 03-2023-05-14
   Note to self on stall fees-Place 03-2023-05-14
   …

 Written to:  ~/Alexandrine Echos/To workbench/2026-12-09 1530 hand-over [k3f9]/
                                                          [ Cancel ]   [ Write the folder ]
```

"Needs a look" lists every chosen row where what arrives in the workbench may surprise the owner: a date that is only the file's date; a date or time the owner typed that differs from the one inside the file; a label whose day differs from the day the workbench will show (section 6.1); a title that is still the old file name; no place; a title or an original file name that holds a real place name when places are coded or left out (section 6.5; a recording whose title does is held back); and a kind of file the workbench cannot take.

The question about places is asked here every time, with the pile's own choice already filled in. Nothing is written until it is answered.

After writing, Echos shows the folder and says what to do next in the workbench, in plain steps. The same steps are in a text file in the folder. When the folder uses code names, the screen also lists each code name with its real place, so the owner can type the real place into the workbench's fieldwork session, where it is protected. That list is on the screen only, never in the folder. Sent rows show "sent on" with the date. Sending again later writes only what has not been sent, unless the owner asks otherwise.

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
- A confirmed place enters a label only as the owner has allowed (section 6.5).

### 6.3 The title

- A title is at most about eight words and sixty characters. It says what kind of recording it is and what it is about: "Interview about stall fees", "Note to self on travel dates".
- It never names a person unless the owner typed the name. The language model is told so. Because a model's obedience cannot be guaranteed, the Send screen shows every label before anything is written.
- A written title is in English whatever language is spoken, unless the pile is set to "titles in the language spoken". *English is assumed: the owner named the languages spoken, not the language of titles (section 14).*
- A typed title is kept as typed, in any script.
- Sources, in the order Echos prefers them: typed by the owner; written by a language model; the original file name. A recording with no speech is titled "No speech".
- **The plain rule gives a stand-in, not a title.** It is the first clear sentence of the transcript, cut at a word boundary, and is shown in the table as "first words" so the owner can recognise the recording. It is in the spoken language and may name a person, so it never enters a label by itself. The owner can accept it as the title, for one row or for many, and it then counts as typed by them.

### 6.4 The label

- The label is `Title-Place-Date` **(owner)**, with the date as year-month-day so that names sort: `Interview about stall fees-Lisbon, Alfama-2023-05-14`.
- With code names chosen it is `Title-Code name-Date`. With no place chosen, or no confirmed place, or the question about places not yet answered, it is `Title-Date` (section 6.5).
- With no title yet, the original file name stands in for the title.
- The date is the calendar day where the recording was made (section 6.1).
- The label is cleaned for use as a file name by the workbench's own rule (`sanitizeSegment` in its `packages/core/src/naming.ts`; its decision record 0003), carried over to the service with its test cases: Unicode NFC; characters that override the direction of text are removed; a run of white space becomes one space; the characters `< > : " / \ | ? *` and control characters become `-`; no space at either end and no trailing dots; Windows reserved names get a `_` prefix; an empty result becomes `_`. Cyrillic and other letters are kept as they are: `Интервью о рынке-Place 03-2023-05-14`.
- The whole label is at most 150 UTF-8 bytes. A Cyrillic letter takes two bytes, so that is about 75 Cyrillic letters. When a label is longer, the title is shortened on a whole character and ends with `…`; the place and the date are never cut.
- Names are compared after NFC. Older Mac disks store a name in a decomposed form (`й` as two characters), so the same label can come back from the disk as different bytes.
- Two recordings in one hand-over folder never share a label. When they would, the start time is added (`…-2023-05-14 1042`), and after that ` (2)`.
- The label names the row in Echos and the copy sent to the workbench. The original file keeps its name.

### 6.5 Places in labels: asked, coded, or left out

The owner's rule **(owner)**: "ask before applying place names and allow for the elimination of place names or else the substitution of code names". How Echos does it is the author's proposal, written after the owner's answer and not yet seen by them.

- **Echos asks before a place name is used in a label.** Each pile has a setting, *places in labels*, with three choices: **real names**, **code names**, **no place**. It starts unanswered, and while it is unanswered labels carry no place.
- Echos asks the first time the owner sets or confirms a place in the pile, and says in one sentence why it matters (section 4). It asks again on the Send screen, every time, where the owner can choose differently for that one hand-over.
- **Code names.** Every place the owner has entered can have a code name. With code names chosen, a place that has none is given the next plain one (`Place 01`, `Place 02`, …), which the owner can change. A code name is never made from the real name.
- **The place key** is the list of code names and the places they stand for. It lives in Echos's store. A Places page shows it and lets the owner edit it. "Save the key to a file" writes it where the owner chooses, never into a hand-over folder, and warns that the key is as sensitive as the places themselves.
- **What a hand-over holds**, by choice:

| Choice | In labels, file names and folder names | In the record file | Coordinates |
|---|---|---|---|
| Real names | the real name | the real name | kept, when the file had them |
| Code names | the code name | the code name, marked as a code | left out |
| No place | nothing | no place | left out |

- **Echos cannot remove a place that is spoken, or written somewhere else.** With code names or no place chosen, it looks for the real place names the owner has entered in each chosen recording's title and original file name, ignoring case. A match is listed under "Needs a look" on the Send screen, and **that recording is held back**: it is not written until the owner changes the title, or says for that one recording that it is to be sent as it is. (A place name can also be an ordinary word, so the owner must be able to say so.) The same holds where the original file name is standing in for the title. Where only the original file name matches, the recording is sent and that name is left out of the record file. Working transcripts may still name places; the Send screen says so and lets the owner leave the transcripts out of the hand-over.
- Changing the choice changes the labels of recordings not yet sent. A hand-over folder already written is never changed.

## 7. How it is built

### 7.1 Approaches considered

**A. A stand-alone sorter that hands over a folder. Chosen by the owner.** Echos does everything itself and writes a folder the workbench imports with what it has today. Nothing in the workbench changes. The owner does the import step, and types the place into the workbench's fieldwork session. The working transcript does not arrive in the workbench yet; it travels in the record file so that it can later.

**B. A sorter that drives the workbench directly.** The same sorter, but Send talks to the workbench's own service: it creates the fieldwork session with its place and imports the recordings into a chosen project in one step. Smoother for the owner. But it needs new work inside the workbench, whose import is governed and audited and still changing, and Echos would then break whenever the workbench's internals change. Kept as a later step: everything built for A is still needed for B.

**C. A sorting screen inside the workbench.** Dropped. Everything in the pile would have to enter a library before the owner had decided to keep it, which is the opposite of sorting first. The owner also asked for a separate small app.

*The owner chose A on 2026-12-09 ("yes stand alone"). B stays a later step.*

**For titles**, three ways were considered: a language model on the computer, a language model at an outside service, and a plain rule with no model. All three are allowed for, behind one switch, because each covers a case the others cannot: the plain rule always works but gives only a stand-in (section 6.3), the outside model is the best, and the local model is the best that stays on the computer. The two that stay on the computer are built, in stages 1 and 3. The outside one is a later piece and for now is not in use **(owner)**.

### 7.2 The parts

One program runs on the owner's computer and serves one page to their browser.

| Part | What it does | Written in |
|---|---|---|
| The service | Finds files, reads their tags, queues the work, transcribes, writes titles, keeps the rows, writes hand-over folders, answers the page | Python |
| The page | The screens in section 5. It only ever talks to the service. | TypeScript and React |
| The format | The record file's definition (a JSON Schema) and one complete example hand-over folder | JSON |

Technical choices. These are the author's and can be replaced with a decision record:

- **Service:** Python 3.12 or 3.13 (not 3.14 yet; section 7.3 says why), FastAPI, SQLite for the rows (with its full-text search for "what was said"), and `uv` with a lock file for the Python environment. The workbench's Node service layer is left out: this program is small, and the speech libraries are Python.
- **Page:** TypeScript in strict mode, React, Vite, Vitest for unit tests, Playwright for tests that drive the real page. pnpm and Node 22, as in the workbench. Colours and typeface follow the workbench's theme, copied from its `packages/ui/src/theme/` with a note of the commit. Its fonts keep their own licences, which are copied with them.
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

**On this computer.** The engine is faster-whisper, as in the workbench's media worker. It runs on Apple-silicon Macs, Intel Macs and Linux. It finds speech first with voice-activity detection, so silence is not transcribed, and it gives out the three numbers the marks below need. It sits behind the Transcriber seam, so another engine can be added later without touching anything else.

**Pinned versions, and why.** The published builds were checked on the Python package index on 2026-12-09.

| Library | Version | Why |
|---|---|---|
| faster-whisper | 1.2.1 | The workbench's version |
| PyAV | 18.1.0 | faster-whisper 1.2.1 uses a call that PyAV 19 removed. Its builds need macOS 14 on Apple silicon and macOS 11 on Intel |
| onnxruntime (it finds the speech) | 1.23.2 | The last version with a build for Intel Macs. It needs macOS 13, and has no build for Python 3.14, which is why Python is 3.12 or 3.13. The workbench pins the same version for Intel Macs (its `services/media-worker/packaging/constraints-macos-x86_64.txt`) |
| CTranslate2 (it runs the model) | 4.9.2, or the newest 4.x that still has builds for both kinds of Mac | Needs macOS 11 |

- **Nothing that runs on the owner's computer may need PyTorch.** It has had no build for Intel Macs since version 2.2.2.

**Which model, for which language.** The reasons are in section 4.

| The recording is in | Model | Notes |
|---|---|---|
| Russian or English | Stock Whisper, in the size the level of care picks | |
| Kazakh | A Whisper model tuned on Kazakh speech, converted for this engine | One size. The level of care does not change it |
| Kazakh and Russian, mixed | Both: each stretch of speech goes to the model for its language | The least certain part of this design |

| Care | Stock model | For |
|---|---|---|
| Quick | `small` | A first idea of what is there. Rough in Russian |
| Balanced (default) | `large-v3-turbo` | Deciding what to keep |
| Careful | `large-v3` | Hard audio. Several times slower |

- **The Kazakh model is chosen in stage 1,** from the openly licensed ones, by the language trial (section 10). The two to try first: `abilmansplus/whisper-turbo-ksc2` (MIT licence; the only one with an independent test, which found between 9 and 19 words in a hundred wrong, podcasts included; it writes lower-case text with no punctuation) and `shyngys879/kazakh-whisper-large-v3-turbo` (Apache-2.0; only its maker's own figures). The choice, its exact revision and its hash go into a decision record.
- **Working out the language.** The owner ticks the languages spoken in the pile (5.2). For each recording Echos listens to several stretches of speech spread through it, and chooses among the ticked languages only. Left to itself, Whisper guesses from the first thirty seconds and from about a hundred languages, and a wrong guess ruins the transcript: in one published test, guessing in place of being told raised the errors on Kazakh by a fifth for the largest model, and more than doubled them for the one before it. The row shows the language and that it was worked out. The owner can set it, on one row or many, and transcribe again.
- **Mixed recordings.** The owner's pile has them **(owner)**. When the stretches disagree, the recording is treated as mixed, and each stretch of speech between pauses goes to the model for its own language. A Kazakh-tuned model must not be given Russian speech, nor the stock model Kazakh. *No published figures exist for speech that moves between Kazakh and Russian with these models, and the one model tuned for it still gets about three words in ten wrong. The language trial tries this route on public samples before the owner relies on it. If it does not help, mixed recordings are transcribed whole in their main language and the row says so.*
- A model is a download of between about half a gigabyte and three gigabytes, fetched once, on first use, after the owner agrees. It is pinned to an exact revision and checked against a known hash, as the workbench does. After that, transcribing on the computer uses no network.
- One transcription runs at a time and uses every core.
- **Speed is measured, not assumed.** Published measurements put the fastest engines for Apple silicon at about three times real time for `large-v3` and seven to ten times for turbo, on an M3 Pro. faster-whisper uses the processor only unless told otherwise, and in one test was about seven times slower than the fastest. For an Intel Mac the one figure found is about real time for turbo, on a 2018 machine with a fast processor for its day. No figure for a plain M3 MacBook was found. So the first look times a short sample on the computer in front of it (5.2), and the stage 1 checklist records how long a real hour took. If that is too slow on the M3, the builder first tries CTranslate2's new and experimental use of the Mac's graphics chip, and then a second engine for Apple silicon behind the same seam (mlx-whisper, which gives out the same three numbers). On an Intel Mac a pile of several hours is an overnight job, or its audio is sent to the M3 to transcribe (stage 4; section 7.8, row 1).
- **Marks on doubtful passages** use the workbench's rules, copied from its `hallucination.py`, so the two programs agree: *low confidence* (average log-probability below -1.0); *no speech* (no-speech probability above 0.6, with text); *repetition* (compression ratio above 2.4, or the same text in three or more segments in a row); *outside speech* (less than 20% of the segment overlaps detected speech); *stock phrase* (a known filler such as "Thank you for watching", only when the segment is also *no speech* or *outside speech*).
- The list of stock phrases is the workbench's. It has two Russian entries and no Kazakh ones. Echos adds the Russian and Kazakh phrases that turn up in the language trial.
- The marks' numbers were set for stock Whisper. Whether they suit the Kazakh model is checked in the language trial; until then its passages are marked by the same rules.

**Considered, and set aside for now**

- NVIDIA's model for Kazakh and Russian (CC BY 4.0) has the best published figures for unscripted Kazakh, and Sber's GigaAM (MIT) the best its own makers claim. Both need PyTorch, so neither runs on an Intel Mac, and GigaAM runs code from its own repository when it is loaded. They are candidates for a later engine on Apple silicon, after that code has been read.
- mlx-whisper and WhisperKit are the fastest on Apple silicon and do not run on Intel Macs. A later engine, if the measured speed calls for one.
- whisper.cpp runs everywhere, but does not give out the numbers the marks need.

**Through an outside service.** Not in use for now **(owner)**; built in stage 4. Section 7.8 lists the services that could work. One adapter for the common transcription interface (a file upload to `/v1/audio/transcriptions`, as OpenAI, Groq and several self-hosted servers offer), so the owner chooses the provider by its address and key.

- The upload is named `audio` plus its extension, never the original file name or the label.
- A recording larger than the service accepts is cut at pauses, sent in parts and joined, with every time kept on the original's clock.
- Where the service does not return the numbers the marks need, the passage is shown as "not checked", never as clean.
- A failed or refused request is retried a few times with a pause, then the row says why it could not be done. Echos never falls back from this computer to the outside service, or the other way, by itself.

### 7.4 Titles and place guesses

| Way | Needs | Notes |
|---|---|---|
| Plain rule | nothing | Always available. Gives a stand-in, not a title (section 6.3). All there is until stage 3. |
| A language model on this computer | A local model server the owner installs (for example Ollama), reached at an address on this computer through the common chat interface | Echos does not bundle a model. If no server answers, the plain rule is used and the row says so. |
| A language model at an outside service | A key, and the owner's say | **Not in use for now (owner).** A later piece, written for a service the owner names. The model is a setting, chosen from the provider's current list when the adapter is written. |

- **The model must read Kazakh and Russian and write English.** Two openly licensed candidates name Kazakh: Qwen3 (Apache-2.0; downloads of 2.5, 5.2 and 9.3 gigabytes for three of its sizes) and Qolda, from ISSAI at Nazarbayev University (Apache-2.0; made for Kazakh, Russian and English; 2.7 to 4.0 gigabytes). Stage 3 tries them on public transcripts in the three languages, and the owner judges the titles. Small models are weak in Kazakh, so a typed title or the first words stay the fallback.
- A title model and a speech model never run at the same time, because the M3 MacBook may have only 8 gigabytes of memory. Whether a local model server runs acceptably on an Intel Mac is not confirmed.
- The model receives the transcript text and the instructions in 6.3. It does not receive file names, places or dates.
- The same call may return a place it heard mentioned, which becomes a guess (section 6.2).
- Model names and interfaces change. Whoever writes an adapter reads the provider's current documentation first.

### 7.5 Safety of the service

- It listens on `127.0.0.1` only.
- A fresh random token is made at each start. Every request must carry it, and the service also refuses requests whose `Host` is not this computer and requests from other web origins. Without this, any web page open in the owner's browser could read their transcripts. How the page receives the token is for the builder to settle in a decision record; the token must not appear in a log.
- Echos keeps its own data in one folder of its own (proposed: `~/Alexandrine Echos/`, with the rows and transcripts under `data/` and hand-over folders under `To workbench/`). It is never inside a pile. The settings page shows where it is, and each pile has "Forget this pile", which deletes its rows and transcripts and nothing else.
- Logs record what happened and to which row, never what was said, a title, a place or a file name.
- **Echos does not encrypt its own store.** Transcripts, real place names and the place key lie in that folder in plain form, protected by the Mac's disk encryption (FileVault). The first time it starts, Echos says so and tells the owner how to see whether FileVault is on. It does not read the setting itself unless that can be done without asking for an administrator's password.
- The place key is never written to a log, a hand-over folder or the counts-only report.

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

### 7.8 Outside services that could work, safest first

The owner's instruction **(owner)**: "whisper locally for now, suggest other apis that could work, prioritizing security." So nothing here is set up. This is a list to choose from later. The choice also depends on what the owner's ethics approval and data plan allow, which this document does not know.

How to read it:

- It was put together on 2026-12-09 from each provider's own documentation and terms (listed under Sources). Terms change, so they are read again before anything is chosen. No account was opened and nothing was sent to any of these services.
- "Safest" is the author's judgement of four things, in this order: whether the audio leaves the owner's own machines; whether the provider says it keeps the audio; whether it says it uses the audio to improve its models; and whether the owner can choose where the audio is processed.
- A service that cannot do Kazakh is no use however safe it is. Published tests of Kazakh are few, and poor for every general-purpose model (section 4). Any service is tried on public Kazakh samples before a real recording goes near it.

| | Where the audio goes | What its own pages say about keeping and using audio | Kazakh, Russian, English | Fits the common adapter (7.3)? |
|---|---|---|---|---|
| 1. **A second computer of the owner's own**, running an open server (whisper.cpp's server, or LocalAI; both under the MIT licence) | Nowhere outside the owner's machines | Nobody else holds anything | The same Whisper models as on this computer | Yes. whisper.cpp's server needs its path set to `/v1/audio/transcriptions`, and takes only WAV unless started with `--convert` |
| 2. **Microsoft Azure AI Speech**, "fast transcription", in a European region | Microsoft, in the region chosen | Fast transcription "doesn't store audio input or transcription output" and stays in the resource's region | All three are listed. Its batch mode can be told which languages to expect, but keeps its results for between six hours and 31 days | No. Its own adapter |
| 3. **Soniox** | A company in the United States; a European region on request | Its terms say it does not train on customers' content. Files and transcripts are deleted after 30 days, or at once on request | All three in one model. It marks the language of each part, which suits speech that moves between languages | No. Its own adapter |
| 4. **Google Speech-to-Text** (Chirp 3), European endpoint | Google, in the EU or the US | Not used to improve the service unless the customer opts in. Batch audio is not stored; transcripts are kept about five days | All three are listed. With automatic detection it writes down "the most prevalent language", so mixed speech suffers | No. Its own adapter |
| 5. **Groq** (Whisper large-v3, hosted) | A company in the United States; anything it keeps is held there | No training on customers' audio. Nothing is kept by default except what is logged, for up to 30 days, for reliability or abuse; "zero data retention" is a setting any customer can switch on | Whisper's own languages, so Kazakh is as weak as Whisper's | Yes, as it is |
| 6. **OpenAI's API** | A company in the United States. A European endpoint and formal zero retention only by arrangement with its sales team | No training by default | Its older model follows Whisper's list, which includes Kazakh, and is to be withdrawn on 2027-02-26. Kazakh in its newer model was not confirmed | Yes, as it is |
| 7. **Gladia** | A company in France | Keeps audio and transcripts for three weeks on paid plans; zero retention on enterprise contracts. Says it never trains on customers' data by default | All three, with switching between them, in one of its models | No. Its own adapter |

Listed, but not recommended as they stand:

- **Amazon Transcribe.** By default it "stores and uses voice inputs" to improve the service. Opting out is done for a whole AWS organisation. Its mixed-language mode leaves Kazakh out.
- **Deepgram.** Requests join its model-improvement programme unless each one opts out. Its mixed-language mode covers Russian and English, not Kazakh.
- **ElevenLabs Scribe.** It has the best independent Kazakh figures found for a general service. But it keeps data by default, and its zero-retention mode is for enterprise contracts only.
- **AssemblyAI.** Its terms allow training; only paid accounts can opt out. It puts Kazakh in its weakest tier.
- **Yandex SpeechKit.** On paper the best fit for these three languages, with the language worked out sentence by sentence, and its pages say it does not store data by default. It is a Russian provider (with an endpoint in Kazakhstan). For field recordings of people, that is a question for the owner and their ethics approval before any other. Its contract terms were not confirmed.
- **No Kazakh at all:** Speechmatics; Mistral's Voxtral.

Not confirmed, and to be checked before choosing any of them:

- whether a data-processing agreement is offered (confirmed only for Azure's OpenAI service, OpenAI, Groq, Gladia and AssemblyAI);
- for Azure AI Speech, a plain statement that audio is not used for training;
- certifications, where not stated above.

One service made for Kazakh, "Soyle" from ISSAI at Nazarbayev University, did best on Kazakh in the one small independent test found (200 sentences; the paper has inconsistencies). No public interface or terms for it were found.

**What the build takes from this.** The common adapter (stage 4) already covers rows 1, 5 and 6. Rows 2, 3, 4 and 7 each need a small adapter of their own behind the same seam, written only when the owner names the service. For every one of them the upload carries no file name, place, date or title (7.3), and the switch and its confirmation (5.5) apply.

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
- **Places appear as the owner chose for this hand-over** (section 6.5): the real name, the code name, or not at all. With code names a folder is named `2023-05-14 Place 03`. With no place each folder is one day, `2023-05-14`.
- A hand-over folder is named with the date and time it was written and a short random tag (`[k3f9]` above), so that two never share a name.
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
  "placesInLabels": "real-names",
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
      "place": { "name": "Lisbon, Alfama", "kind": "real", "source": "typed", "lat": null, "lon": null },
      "transcript": {
        "file": "working transcripts/Interview about stall fees-Lisbon, Alfama-2023-05-14.txt",
        "language": "en",
        "madeBy": { "where": "this-computer", "model": "…" },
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
- `placesInLabels` is `real-names`, `code-names` or `none` (section 6.5). With `code-names`, every `place.name` and every group's `place` is a code name, `place.kind` is `code`, and `lat` and `lon` are null. With `none`, `place` is null in every recording and every group.
- `originalName` is the file's name only, never its path. It is null where section 6.5 leaves it out.
- `transcript` is null, and there is no `working transcripts` folder, when the owner left the transcripts out.
- `madeBy.where` is `this-computer` or `outside-service`. The second also carries `service`, the service's host name.
- `transcript.language` is the recording's language as a two-letter code (`kk`, `ru`, `en`), or `mixed`. In a mixed recording each segment carries its own `language` and names its own `model`.
- The record file holds transcripts, so it is as sensitive as the recordings. It stays on the owner's disk beside them.

**One definition.** The format is written down once, as a JSON Schema in `format/`, with one complete example hand-over folder kept as a test fixture whose audio is made by a script (tones, not speech). Echos's tests check that what it writes matches the schema. A later workbench importer takes a pinned copy of the schema and the example. This is the pattern the recorder's design uses for its session folder.

### 8.3 What the owner does in the workbench

For each folder under `for the workbench/`: import it as a folder of device media, choose or create the fieldwork session, and type the place. The folder's name shows the place, or its code name; where it is a code name, Echos's screen after Send shows the real place beside it (section 5.6). The recordings arrive titled with their labels. The workbench then makes its own transcript of each when asked.

### 8.4 How compatibility is kept, not assumed

- **A hand-over checker** in this repository reads a hand-over folder and verifies it: the record file matches the schema; every listed file exists with the stated hash; each copy has the same bytes as its original; the import folders hold only `.m4a`, `.wav` and `.mp3`; no name breaks the naming rules; no two labels collide; and with code names or no place, no place field holds coordinates and every place is marked as the choice requires. Names are compared after NFC. It runs against the example folder in the tests and can be run by the owner against a real one.
- **Time readings are compared.** For the test files, the time Echos reads from a tag must equal the time the workbench's reader (ExifTool) gives, using the tag order in section 4. The day the workbench will show is worked out the same way, so that the Send screen's warning (section 6.1) is tested too.
- **From stage 2 on, each stage's owner checklist ends with a real import**: the owner imports a hand-over folder into the workbench and compares what arrives with what Echos showed.
- The workbench facts in section 4 are pinned to the commit they were read at. When the workbench's import changes, the checker's rules are reviewed.

## 9. Constraints that bind the build

- **Tests first.** No behaviour is written before a test that fails without it.
- **Tests never use the network, a real key or a real recording.** The transcriber and the title writer have scripted stand-ins. Audio for tests is made by the tests. The slow test arrives in stage 1 and is run only on request. It downloads the `small` model, fetches one short openly licensed clip in Russian and one in English, checks each against a known hash, and transcribes them; once the Kazakh model is chosen it does the same for Kazakh. No clip is committed.
- **No real recording, transcript, label, place or key is ever committed**, or pasted into an agent's session. The one thing from a real pile that may be shown to an agent is the counts-only report from stage 0.
- **The rules in section 2 ("what must never happen") each have at least one test** that would fail if the rule were broken. For rule 2 that means a test that runs a whole pile with the outside service off and fails on any attempt to open a network connection.
- Text from files, transcripts and services is shown as text, never as HTML.
- Everything is reachable from the keyboard; text size follows the browser's; colour is never the only carrier of meaning.
- No secret in an address, a log or an error.
- Dependencies are pinned exactly.
- **The licence is AGPL-3.0-or-later (owner).** Code or data taken from the workbench (the naming rule and its tests, the marks on doubtful passages, the list of stock phrases, the theme) is copied with a note of the file and the commit it came from. Every dependency's licence must be compatible with the AGPL, and the licences are listed.
- **Both kinds of Mac.** Every pinned version must have a published build for Apple silicon and for Intel Macs (section 7.3). The automatic checks install everything and run the fast tests on both. GitHub offers an Intel Mac runner (`macos-15-intel`, named in the workbench's workflow); the builder confirms it is still offered. Mac runners cost nothing while this repository is public and ten times the Linux rate if it is made private, so the Mac checks run when the pinned versions change and on request, not on every push.
- **The rule on places (section 2, rule 10) has its test:** it writes one hand-over with code names and one with no place, and fails if a real place name entered for the pile appears as the place in any name or in a place field, or if a recording whose title holds one is written without the owner's say.

## 10. Testing

- **Unit tests:** the label rules, including the workbench's naming cases, labels in Cyrillic and in mixed scripts, the byte limit on them, and names in decomposed form; the three choices for places in labels, code names, the place key, and the search for real place names in titles and file names; the order of sources for "when" and "where"; time zones and the calendar day; file-name date patterns; the doubtful-passage marks; the plain-rule stand-in; the store, including restart in the middle of work; duplicates and moved files.
- **The format:** the record file against its schema; the checker against the example folder and against deliberately broken copies of it.
- **The service as a whole,** with the stand-ins: a pile from first look to hand-over folder.
- **The page,** driven by Playwright against the real service with the stand-ins: every screen in section 5, by keyboard.
- **The language trial** (stage 1; on request; needs the network; never part of the everyday checks): openly licensed public samples in Kazakh, Russian and English, and mixed Kazakh and Russian if a public source can be found, are transcribed with each candidate model and each route, and the share of words wrong is written to a report. It decides the Kazakh model and says whether the mixed route is worth having. FLEURS has all three languages under CC BY 4.0.
- **The owner's checklist** at the end of each stage, in plain language: what to do on the Mac with a real pile, and what to compare.
- **A plain-language report** of all test results: one Markdown file that names each area of the program in ordinary words and says how many of its checks passed and failed, and which failed, so that the owner can read it without knowing the code.

## 11. Stages

Each stage ends with something the owner can use. A plan is written for a stage before it is built (see `AGENTS.md`). The M3 MacBook comes first **(owner)**; the Intel Macs are checked once sending works. Send comes before written titles because the hand-over to the workbench is the part most likely to hold a surprise, and it is better met early. Until stage 3 the owner types titles or accepts the stand-ins. The owner can ask for stages 2 and 3 to be swapped.

0. **Ground, and a first look.** The repository is set up so that every command `AGENTS.md` gives to stage 0 works, and the checks run automatically on Linux and on both kinds of Mac. A first, empty service and page are part of it, so that the whole chain is proved from the start: the service listens on `127.0.0.1` with its token (section 7.5), the page shows the program's name and version and that there are no piles yet, and one test drives the real page against the real service. Then one small tool: `echos look <folder>`, which prints a report made to be passed back to the builder, holding counts and shapes only (section 11.1). The owner runs it on the real pile, on the M3 MacBook, and passes the report back. What it shows settles the tag-reading and file-name rules, and is written into a decision record.
1. **The sorting table,** on the M3 MacBook. Piles; the first look; "when" from files; transcription on this computer in Kazakh, Russian and English, with the marks; the table; the single-recording screen with player and transcript; typed titles, places and dates, in any script; setting many rows at once; the question about places in labels, code names and the place key (section 6.5); "first words" stand-ins and accepting them; labels; search; transcribing again on request; pause, resume and restart. Its checklist has the owner try each level of care on a few of their own recordings in each language, and say which is good enough (section 7.3).
2. **Send to the workbench.** Choosing; the Send screen, with its question about places and its "needs a look" list; the hand-over folder, record file, schema, example folder and checker; "sent on"; the owner's first real import. **Then the first check on an Intel Mac:** the owner installs Echos on one, runs the same checklist on a small pile, and reports how long transcription takes.
3. **Written titles, on the computer.** Titles from a language model that runs on the owner's own computer; place guesses from speech; "Write it again". It is tried first on public samples in the three languages, because small models are weak in Kazakh (section 7.4).
4. **Transcription somewhere else.** The settings page and keys; the adapter for the common interface; cutting long recordings; the switches for each pile and their confirmations; the record of where each thing was made. It is checked first against a server on a second computer of the owner's own. A company's service is added only when the owner names one (section 7.8).
5. **Later pieces, in an order to agree:** copies converted to `.m4a` for kinds the workbench cannot take; place names from coordinates, without the network; recorder session folders; piles in cloud-drive folders; a title writer at an outside service; approach B.

### 11.1 What `echos look` prints

This report leaves the owner's computer. So it is narrower than the first-look screen of section 5.2, which is for the owner's own eyes and arrives in stage 1. **It never prints the name of a file or a folder, or any word from one, or a date, a time zone, a place, or anything that was said.** It reads each file's tags and length, and its bytes only to tell whether two files are the same. It loads no speech model, opens no network connection, and writes nothing into the folder it looks at. It prints to the screen, and can save the same text to a file the owner names, outside the pile.

**What it looks at**

- Every file under the folder. Links are not followed. A name that begins with a dot is counted and skipped.
- A file is opened only when its extension is on Echos's list of audio and video kinds; the list is in the code and in a decision record. What is inside then decides: sound with no moving picture is a recording; a moving picture is video, and left out; a file that cannot be read is counted with the reason. A file with any other extension is counted as "other" and not opened.
- A file that a cloud drive has not downloaded is counted and not opened, because opening it would fetch it.
- A folder that holds a `session.json` whose `format` is `ao-field-session` is counted as one recorder session, and nothing in it is opened.

**What it prints**

| Line | What it holds |
|---|---|
| Recordings | How many, their total length, and how many of each kind (`m4a`, `mp3` and so on) |
| Left out | How many videos, other files, hidden files, recorder sessions, and files not downloaded |
| Could not be read | How many, with each reason and its count |
| Same recording twice | How many files have the same bytes as another |
| Time tags | For each tag that holds a time: its name, how many files carry it, and the shape of its value, with each digit as `9` and any mark of a time zone kept as a mark, its sign hidden (`9999-99-99T99:99:99Z`, or ending `±9999`) |
| Tag against the file's own date | How many files have the two equal to the minute, a whole number of hours apart, or otherwise. The number of hours is not printed: it would say where the recordings were made |
| No time tag | How many |
| Place tags | For each tag that holds a place: its name and how many files carry it. Never its value |
| File-name shapes | Each shape and its count. A run of Latin letters is `a`, a run of Cyrillic letters is `я`, a run of letters in any other script is `x`, each digit is `9`, and other characters stay as they are |
| Dates in file names | How many names hold digits that read as a date; and where the digits could be read two ways, how many read as year first and how many as day first |
| Recorder stock names | How many names match each entry in Echos's own list of the names phone recorders give, for phones set to English, Russian or Kazakh. The list's own label is printed, never the file's name |
| This computer | Apple silicon or Intel, the processor's name, the memory, and the macOS version |

## 12. Left to the builder

- How the page receives the service's token (7.5), within the rule that it never reaches a log.
- The library used to read tags, within the rule that readings agree with the workbench's (6.1, 8.4). PyAV is already present and is the first thing to try.
- The starting list of recorder stock names (for phones set to English, Russian or Kazakh) and of file-name date patterns. Stage 0's report shows which of them occur and what is missing.
- How the owner starts Echos, and later a double-click way to do it.
- The folder picker's limits (which folders it shows).
- How long recordings are cut for an outside service, within 7.3.
- The exact wording of every message, in the workbench's plain style.
- The exact size limits: longest title, how many rows the table shows at once.
- Where Echos keeps its data, within 7.5.
- Whether to run the workbench's own importer against the example hand-over folder in an automated test.
- Dark appearance, following normal practice.
- The library used to cut text on whole characters in the Python version of the naming rule (6.4).
- How the Kazakh model is had in a form the engine can load: a trustworthy ready-made conversion pinned by revision and hash, or one made once with a script kept in this repository and published as a release file here, with its licence. Converting needs PyTorch, so it is never done on the owner's computer.
- How many stretches of speech are listened to when a recording's language is worked out, and how sure Echos must be before it calls a recording mixed.
- How a title or a file name is matched against real place names (6.5): at least the whole name and each part between commas, ignoring case.
- Which openly licensed clips in Kazakh, Russian and English the slow test and the language trial fetch. They are pinned by hash and never committed.

## 13. Decisions at a glance

**The owner's**

| Topic | Choice |
|---|---|
| What it is | A tool to process a large amount of existing audio, label it, and choose what to import to the workbench |
| Shape | A web app with a small service, run on a computer |
| Recording | Not part of this; other parts of the stack record |
| The pile | Mostly from phones; several hours; in Kazakh, Russian and English, with Kazakh and Russian mixed inside recordings |
| Transcription | On the computer, or pushed out to an outside service. On the computer only, for now |
| Label | `Title-Place-Date`; the title from a summary of the audio, or typed |
| Places in labels | Asked before use; can be left out, or replaced by code names |
| Approach | A: stand-alone, hands over a folder. B later |
| Computers | An M3 MacBook first; Intel Macs after |
| Licence | AGPL-3.0-or-later |
| Name and home | Alexandrine Echos, in `MaquisChat/AlexandrineEchos`, set up so any agent can build it |

**The author's, in the first draft. The owner read them and accepted them as a whole on 2026-12-09.**

| Topic | Choice |
|---|---|
| Originals | Only ever read |
| Working transcript | For deciding; the workbench still makes its own |
| Outside service | Off until switched on for a pile, with a confirmation |
| "When" and "where" | Best source available, source always shown; place mostly typed, on many rows at once |
| Label details | Date as year-month-day; `Title-Date` when no place; start time added on a clash; typed titles win; names the copy, not the original |
| Titles need a second step | Whisper cannot summarise; a language model writes the title, or the owner types it |
| Recorder session folders | Left alone in this version. This differs from what the owner was first told; they have since been told |
| Guesses | A guessed place or title never enters a label or a hand-over until confirmed. A date taken from the file's own date is used, and shown as unsure |
| Plain-rule titles | Stand-ins only; they enter a label only once the owner accepts them |
| Times that differ from the file's | Echos never rewrites a file's time; the workbench shows the file's own, and the Send screen warns |
| Doing work again | Only when the owner asks; a change of settings affects only work not yet done |
| Order of stages | Send before written titles |
| Titles | No personal names unless typed |
| Technology | Python service, TypeScript and React page, SQLite |
| Hand-over folder | Same-bytes copies named by label, one folder per day and place, a record file beside them |
| Kinds the workbench cannot take | Sorted and transcribed, but not sent, in this version |
| First stage | A counts-only look at the owner's real pile |

**The author's, new on 2026-12-09. Written after the owner's answers; the owner has not yet seen them.**

| Topic | Choice | Where |
|---|---|---|
| How the question about places works | Asked when the first place is set and again at every Send; plain code names such as `Place 01`; a place key kept in Echos's store; a search for real place names in titles and file names; coordinates left out with code names | 6.5 |
| A title that names a place | Held back at Send until the owner changes it or says to send it as it is | 6.5 |
| Echos's own store | Not encrypted; relies on the Mac's disk encryption, and says so | 7.5 |
| What `echos look` prints | Counts and shapes only: no names, dates, time zones or places | 11.1 |
| Stage 0 | Includes a first, empty service and page, so the whole chain is proved early | 11 |
| Speech models | Stock Whisper for Russian and English (`small`, `large-v3-turbo`, `large-v3`); a Kazakh-tuned Whisper for Kazakh; mixed recordings split by stretch of speech | 7.3 |
| Working out the language | From among the languages ticked for the pile, from several stretches; the owner can set it | 7.3 |
| Engine | faster-whisper first, on every computer; a faster one for Apple silicon only if the measured speed calls for it | 7.3 |
| Python | 3.12 or 3.13, because of the builds for Intel Macs | 7.3 |
| Title language | English, with a setting for the language spoken | 6.3 |
| Title model on the computer | Chosen in stage 3 from open models that name Kazakh | 7.4 |
| Stages | Written titles on the computer (3) split from transcription somewhere else (4); the first Intel Mac check after stage 2 | 11 |
| Outside services | None set up; a list to choose from, safest first | 7.8 |
| Copying from the workbench | Allowed, now that the licences match, with a note of the source | 9 |

## 14. The owner's answers, and what is still open

The first draft asked seven questions. The owner answered them on 2026-12-09.

| Question | The owner's answer | What follows |
|---|---|---|
| 1. Approach | "yes stand alone" | A is built. B stays a later piece (7.1) |
| 2. Languages | "english Kazakh Russian" | Stock Whisper is not enough for Kazakh; a Kazakh-tuned model is used (4, 7.3). Cyrillic everywhere (6.4) |
| 3. The Macs | "intel macs, m3 macbook to start" | The M3 first; versions pinned so that Intel Macs can follow; macOS 13 or later on Intel (7.3) |
| 4. Outside services | "whisper locally for now, suggest other apis that could work, prioritizing security." | Nothing outside is set up. The suggestions are in 7.8 |
| 5. Places in file names | "ask before applying place names and allow for the elimination of place names or else the substitution of code names" | 6.5, and rule 10 in section 2 |
| 6. Licence | "agpl" | AGPL-3.0-or-later, as the workbench. `LICENSE` is in the repository |
| 7. Names | "yes use the name alexandrine echos and the github repo of the same name" | The name and the repository are settled |
| Asked afterwards: do people switch between Kazakh and Russian inside one recording? | "yes" | The mixed route in 7.3 is needed, not optional. The language trial must include mixed speech, or say plainly that no public sample of it could be found |

**Still open.** None of these stops stage 0.

1. **The language of written titles.** English is assumed (6.3). *Wanted before stage 3.*
2. **The Intel Macs.** Which macOS do they run, and how old are they? Transcribing on them needs macOS 13 or later, and will be slow. *Wanted before the Intel check at the end of stage 2.*
3. **The proposals marked new in section 13,** above all how the question about places works (6.5). *Wanted before stage 1 is planned.*
4. **The earlier repository,** `MaquisChat/AlexandrineAudioSort`. Nothing uses it. Deleting or archiving it is for the owner to do.
5. **An outside service, if ever.** Section 7.8 is the list. Nothing is built for one until the owner names it and their ethics approval allows it.

Accepted with the first draft, and repeated here because each one changes what the owner will see:

- A kind of file the workbench cannot take is sorted but not sent, and converting comes later.
- Recorder session folders are left alone.
- Echos keeps its own data in `~/Alexandrine Echos/`.
- The shortest recordings are transcribed first.
- Sending comes before written titles; until then the owner types titles or accepts the "first words".
- Echos never rewrites the time inside a file. Where the owner's correction or the local day differs from the file's own time, the workbench shows the file's and Echos warns before sending.

## Sources consulted

On what phone recordings carry (user reports; no official statement found):

- "Voice Memos not uploading location/time/data", iNaturalist forum: https://forum.inaturalist.org/t/voice-memos-not-uploading-location-time-data/49151
- "What metadata, if any, is read from audio files?", iNaturalist forum: https://forum.inaturalist.org/t/what-metadata-if-any-is-read-from-audio-files/3585
- "Voice Memos not recording location", Apple Community: https://discussions.apple.com/thread/255496258
- A script for exporting Google Recorder recordings with their details: https://gist.github.com/zsarge/175ec7ea6513b62c7e9b8acfac1d705f

On Kazakh and Russian speech, the models and the Macs (sections 4, 7.3 and 7.4), read on 2026-12-09:

- The Whisper paper, tables 11 and 13 (error rates by language and model size; hours of training speech): https://arxiv.org/pdf/2212.04356
- "Using Songs to Improve Kazakh ASR" (independent figures for stock and Kazakh-tuned Whisper, including podcasts and talk shows): https://arxiv.org/pdf/2603.00961
- OpenAI's note on the turbo model: https://github.com/openai/whisper/discussions/2363
- The Kazakh-tuned models: https://huggingface.co/abilmansplus/whisper-turbo-ksc2 and https://huggingface.co/shyngys879/kazakh-whisper-large-v3-turbo and https://huggingface.co/olzhasAl/whisper-large-v3-tulpar
- A model tuned on mixed Kazakh and Russian speech: https://huggingface.co/KRASR/kazakh-russian-asr-whisper-large-v3-lora
- NVIDIA's Kazakh and Russian model: https://huggingface.co/nvidia/stt_kk_ru_fastconformer_hybrid_large
- GigaAM: https://github.com/salute-developers/GigaAM
- Measured speeds and the effect of forcing the language (WhisperKit's published benchmark data): https://huggingface.co/spaces/argmaxinc/whisperkit-benchmarks/tree/main/dashboard_data
- Speed on an Intel Mac, one report: https://mytranscriber.app/blog/benchmarks/2026-05-18/transcription-speed-on-your-mac
- Engines compared on Apple silicon, one report: https://github.com/anvanvan/mac-whisper-speedtest
- faster-whisper: https://github.com/SYSTRAN/faster-whisper
- CTranslate2's hardware support: https://github.com/OpenNMT/CTranslate2/blob/master/docs/hardware_support.md
- Published builds for each kind of Mac: https://pypi.org/project/ctranslate2/#files and https://pypi.org/project/onnxruntime/#files and https://pypi.org/project/av/#files and https://pypi.org/project/torch/#files
- Language models that name Kazakh: https://qwenlm.github.io/blog/qwen3/ and https://ollama.com/library/qwen3/tags and https://huggingface.co/issai/Qolda

On outside services (section 7.8), each provider's own pages, read on 2026-12-09:

- Microsoft Azure AI Speech: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=stt and https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/speech-service/speech-to-text/data-privacy-security and https://learn.microsoft.com/en-us/azure/ai-services/speech-service/batch-transcription-create
- Microsoft Azure's OpenAI service: https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy
- Soniox: https://docs.soniox.com/stt/concepts/supported-languages and https://docs.soniox.com/stt/security-and-privacy and https://docs.soniox.com/stt/data-residency and https://soniox.com/policies/terms-of-service
- Google Speech-to-Text: https://docs.cloud.google.com/speech-to-text/v2/docs/speech-to-text-supported-languages and https://docs.cloud.google.com/speech-to-text/docs/data-usage-faq and https://docs.cloud.google.com/speech-to-text/docs/models/chirp-3
- Groq: https://console.groq.com/docs/speech-to-text and https://console.groq.com/docs/your-data
- OpenAI: https://developers.openai.com/api/docs/guides/speech-to-text and https://developers.openai.com/api/docs/guides/your-data and https://developers.openai.com/api/docs/guides/data-residency
- Gladia: https://docs.gladia.io/chapters/language/supported-languages and https://docs.gladia.io/chapters/limits-and-specifications/data-retention.md and https://gladia.io/compliance-hub
- Amazon Transcribe: https://docs.aws.amazon.com/transcribe/latest/dg/opt-out.html and https://docs.aws.amazon.com/transcribe/latest/dg/lang-id-batch.html
- Deepgram: https://developers.deepgram.com/docs/models-languages-overview and https://developers.deepgram.com/trust-security/your-data
- ElevenLabs: https://elevenlabs.io/docs/capabilities/speech-to-text and https://elevenlabs.io/docs/resources/zero-retention-mode
- AssemblyAI: https://www.assemblyai.com/docs/getting-started/supported-languages and https://www.assemblyai.com/docs/data-retention-and-model-training.md
- Yandex SpeechKit: https://aistudio.yandex.ru/docs/en/speechkit/stt/models and https://aistudio.yandex.ru/docs/en/speechkit/concepts/support-headers
- Speechmatics: https://docs.speechmatics.com/speech-to-text/languages
- Mistral: https://docs.mistral.ai/studio/audio/specs-and-limits/languages
- whisper.cpp's server: https://github.com/ggml-org/whisper.cpp and https://raw.githubusercontent.com/ggml-org/whisper.cpp/master/examples/server/README.md
- LocalAI: https://github.com/mudler/LocalAI and https://localai.io/docs/models/capabilities/audio/audio-to-text/
- The independent test of Kazakh: https://www.mdpi.com/2078-2489/16/10/879

In the workbench (`MaquisChat/AlexandrineOxiana` at `264fd93`): `packages/library/src/import/device.ts`, `packages/library/src/import/sidecar.ts`, `packages/library/src/extract/exif.ts`, `packages/library/src/repo/fieldwork.ts`, `services/media-worker/` (its README, `transcribe.py`, `hallucination.py`, `pyproject.toml`), `docs/adr/0001` to `0003`, and its design in `docs/superpowers/specs/`.

In the recorder (`MaquisChat/AlexandrineScrivner` at `47bb40e`): `docs/superpowers/specs/2026-11-23-field-notebook-recorder-design.md`.

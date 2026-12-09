# Handoff: Alexandrine Echos, from design to build

- **Written:** 2026-12-09, at the end of the design conversation with the owner.
- **For:** whoever builds Echos next, whichever agent or person. You need nothing but this repository.
- **What this is:** the short brief. The design says what to build; `AGENTS.md` says how work is done here; `docs/STATUS.md` says where the work stands today. This file says what is settled, what your first task is, and what will trip you up. It is not updated as the work goes on. `docs/STATUS.md` is.

## In one minute

- **Echos** sorts a pile of existing recordings, mostly from phones, in Kazakh, Russian and English. It works out when and where each was recorded, transcribes it on the owner's own computer, gives it a label of the form `Title-Place-Date`, and writes the ones the owner chooses into a folder that their research workbench imports.
- **The design is approved** by the owner (2026-12-09), apart from the last table of its section 13, which holds proposals written after their answers that they have yet to see. The design is `docs/superpowers/specs/2026-12-09-echos-audio-sorter-design.md`.
- **Nothing is built.** There is no code, and none of the commands in `AGENTS.md` exists yet.
- **Your first task** is to write the plan for stage 0, and then to build stage 0. It is described below.
- **The owner** is a researcher with limited coding experience who directs the work. Write to them in plain words.

## What is settled

Do not reopen these. They are the owner's own decisions.

| Topic | The owner's decision |
|---|---|
| What it is | A web app with a small service, run on a computer, for recordings that already exist |
| Approach | Echos stands alone and writes a folder; the owner imports it in the workbench themselves |
| Languages | Kazakh, Russian and English |
| Computers | An M3 MacBook first; Intel Macs after it |
| Transcription | On the computer only, for now. It must stay possible to push it out to an outside service later |
| Label | `Title-Place-Date`; the title is written for the owner or typed by them |
| Places | Echos asks before a place name is used in a label. The owner can leave places out, or use code names |
| Licence | AGPL-3.0-or-later, the same as the workbench |
| Name and home | Alexandrine Echos, in this repository |

The owner also read the first draft's proposals and accepted them as a whole; the design's section 13 lists them in its second table. Its third table holds the newer proposals. Build to the design as written, and expect that the owner may change some of those.

## Your first task: stage 0

**Before anything else,** read `docs/STATUS.md`, then `AGENTS.md`, then the design. For stage 0 the sections that matter most are 2, 7.2, 7.3 (the pinned versions), 7.5, 9, 11 and 11.1.

**Then write the plan** as `docs/superpowers/plans/YYYY-MM-DD-stage-0-ground-and-first-look.md`, in the form `AGENTS.md` describes, and commit it before the first task.

**Stage 0 is finished when all of this is true:**

1. On a clean copy of the repository, every command marked "0" in the table in `AGENTS.md` exists and works. The two marked "1" (`pnpm test:slow` and `pnpm trial`) belong to stage 1; do not make empty versions of them.
2. The Python versions are pinned as the design's section 7.3 says, in a lock file, and install on Linux, on an Apple-silicon Mac and on an Intel Mac.
3. The automatic checks run on GitHub: on Linux for every push, and on both kinds of Mac when the pinned versions change and on request (design, section 9).
4. There is a first, empty service and page. The service listens on `127.0.0.1` only and refuses a request that does not carry its token, and tests prove both. The page shows the program's name, the version it got from the service, and that there are no piles yet. `pnpm e2e` drives that page against that service.
5. `pnpm echos look <folder>` prints what the design's section 11.1 lists, and nothing else.
6. Tests prove that `echos look` never prints a file's or folder's name or a word from one, a date, a time zone, a place or anything said; never writes into the folder it looks at; never opens a file that has not been downloaded or anything inside a recorder session folder; and opens no network connection. The files those tests use are made by the tests.
7. `docs/owner-checklist.md` tells the owner, in plain steps, how to set Echos up on the M3 MacBook, run `echos look` on their real pile, and what to send back.
8. The decisions you made are in `docs/adr/`, and `docs/STATUS.md` is up to date.

Stage 0 has no speech model, no transcript and no hand-over folder. `format/` arrives with stage 2.

**Then stop and hand to the owner.** They run `echos look` and pass back the report. What it shows about their phones' files settles the rules for reading times and file names, which stage 1 needs. Do not start stage 1 before it.

## What will trip you up

Each of these was checked while the design was written. Where it says "read", someone read the page or the code; nothing here was proved by running Echos, because there is no Echos yet.

1. **Ordinary Whisper cannot do Kazakh.** Its best models get between a fifth and a third of the words wrong on read speech, and most of them wrong on unscripted speech. Do not simplify the design to one model for all three languages. Kazakh goes to a Kazakh-tuned model (design, 7.3), chosen by the language trial in stage 1.
2. **Never let the engine guess the language freely.** Left alone it guesses from the first thirty seconds and from about a hundred languages. The owner ticks the pile's languages and Echos chooses among those only.
3. **Mixed Kazakh and Russian speech is the least certain part.** No published figures exist for it. The design sends each stretch of speech to the model for its language, and says to try that on public samples first. If the trial shows it does not help, say so and fall back as the design describes. Do not present it as working until it has been tried.
4. **The pinned versions exist for a reason.** onnxruntime stays at 1.23.2 (the last with an Intel Mac build), PyAV at 18.1.0 (faster-whisper 1.2.1 breaks with 19), and Python at 3.12 or 3.13. Before raising any of them, look at the published builds for `macosx` and `x86_64`. The workbench keeps the same Intel pin in `services/media-worker/packaging/constraints-macos-x86_64.txt`.
5. **Nothing on the owner's computer may need PyTorch.** It has no Intel Mac build. This rules out several otherwise attractive speech models, and it means the Kazakh model is converted for the engine somewhere else, never on the owner's Mac (design, section 12).
6. **Speed is unknown.** No measurement for a plain M3 MacBook was found, and faster-whisper uses the processor only by default. Measure on the owner's machine and report it. Do not promise a time.
7. **Phone files.** They usually carry the recording time in UTC with no time zone, so the calendar day depends on where the recording was made. They usually carry no place. This is likely, not certain; stage 0 finds out from the owner's own files.
8. **The report from `echos look` leaves the owner's computer.** That is why it holds counts and shapes only. Even the number of hours between two times is left out, because it would say where the recordings were made. If you want to add a line to it, ask the owner first.
9. **The workbench was read, not run.** It imports `.m4a`, `.wav` and `.mp3` only, titles each recording with its capture date, device and file name, and reads the capture time from tags inside the file (design, section 4). Its Mac app needs macOS 15. The owner's first real import, at the end of stage 2, is the proof.
10. **Cyrillic.** A Cyrillic letter is two bytes, so the 150-byte limit on a label is about 75 letters. Older Mac disks hand names back in a decomposed form, so compare names after NFC.
11. **Places.** Until the owner has answered the question about places, labels carry no place. With code names or no place, a real place name must not stand as the place in anything Echos writes, and a recording whose title holds one is held back (the design's rule on places in section 2, and section 6.5). The list that links code names to places never leaves Echos's own store.
12. **Your own session cannot see the owner's pile or run the workbench.** It may also be unable to reach the site the speech models are downloaded from. `pnpm check` must never need that. `pnpm test:slow` and `pnpm trial` do, so say so when you cannot run them.
13. **Names of models and services go stale.** The two Kazakh models and the services in the design's section 7.8 were as described on 2026-12-09. Check the licence, the exact revision and the terms again at the moment you use one.

## What only the owner can do

- Run `echos look` on the real pile and pass back the counts-only report.
- Judge whether a transcript is good enough, in each language, and say how long transcription took on each Mac.
- Import a hand-over folder into the workbench and compare what arrives.
- Check that the Mac's disk encryption (FileVault) is on. Echos's own store is not encrypted.
- Answer the questions below.

Write the steps for each of these into `docs/owner-checklist.md`. A stage is not finished until the owner reports back.

## Still open with the owner

None of these stops stage 0. They are the design's section 14, with its numbers.

1. Do people switch between Kazakh and Russian inside one recording? Assumed yes. *Wanted before stage 1 is planned.*
2. The language of written titles. English is assumed. *Wanted before stage 3.*
3. Which macOS the Intel Macs run. Transcribing on them needs macOS 13 or later. *Wanted before the Intel check at the end of stage 2.*
4. The newer proposals in the last table of section 13, above all how the question about places works (design, 6.5). *Wanted before stage 1 is planned.*
5. What happens to the earlier repository, `MaquisChat/AlexandrineAudioSort`. Nothing uses it. *Any time; it is for the owner to do.*
6. An outside service, if the owner ever wants one. The design's section 7.8 lists the candidates, safest first. Build nothing for one until the owner names it.

## What was not checked

- No code has been run, because none exists.
- The facts about the workbench come from reading its code at commit `264fd93`.
- The figures on Kazakh and Russian speech, on speed, and on each outside service's terms come from one pass of reading the sources listed at the end of the design, on 2026-12-09. They were not checked a second time, and every accuracy figure is for read or broadcast speech, not phone recordings.
- Which builds each library publishes for each kind of Mac was checked directly on the Python package index on 2026-12-09.

## Handing on in your turn

Before you stop: tick what you finished in the plan, write down each decision in `docs/adr/`, and bring `docs/STATUS.md` up to date, including what you could not check. The next builder starts from `docs/STATUS.md`, not from this file.

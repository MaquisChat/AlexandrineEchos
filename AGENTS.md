# Alexandrine Echos: guide for any agent

Echos is a small program that sorts a pile of existing audio recordings: it works out when and where each was recorded, transcribes it, gives it a label, and hands the ones the owner chooses to their research workbench.

This file is for whoever builds it, whichever tool they are. Nothing here depends on a particular agent, plugin or skill. `CLAUDE.md` only points here; put instructions in this file.

## Read these first, in this order

1. `docs/STATUS.md`: where the work stands, what is next, and what is waiting for the owner. **Start every session here and update it before you stop.**
2. `docs/HANDOFF.md`: the brief from the design conversation to whoever builds. Read it once, when you are new to this work. It says what is decided, what will trip you up, and what your first task is.
3. `docs/superpowers/specs/2026-12-09-echos-audio-sorter-design.md`: the design. It says what to build and what must never happen. The owner has approved it, apart from the newer proposals in the last table of its section 13, which they have yet to see.
4. The plan for the current stage in `docs/superpowers/plans/`, if one exists.
5. `docs/adr/`: decisions made along the way.

## How work is done here

**One stage at a time**, in the order of the design's section 11.

**Plan before building.** Before a stage is built, write its plan as `docs/superpowers/plans/YYYY-MM-DD-stage-N-<name>.md`. A plan is a list of tasks, each small enough to finish and check in one sitting. Each task names the files it touches, the tests to write first, the command that proves it works, and what the owner will be able to see. Commit the plan before the first task.

**Each task:**

1. Write a test that fails without the change.
2. Make it pass with the least code that does.
3. Run `pnpm check`. Everything must pass.
4. Commit and push.
5. Tick the task off in the plan and update `docs/STATUS.md`.

**Say only what you have checked.** When you report that something works, give the command you ran and what it printed. If something was not checked, say so.

**When the design is wrong or silent:**

- If the answer changes what the owner sees, what is stored, or what leaves the computer, stop. Write the question under "Waiting for the owner" in `docs/STATUS.md` and ask the owner. Do not guess.
- Otherwise decide, and record the decision and the reason in a new file in `docs/adr/` (copy `0000-template.md`).
- Never change the design document without the owner's word. Add an entry to `docs/adr/` and note it in `docs/STATUS.md`.

**The owner has limited coding experience and directs the work.** Write to them in plain words. Tell them what they can now do or see, not which files changed.

## Rules that apply to every task

These come from the design's sections 2 and 9. The design requires, for each one, a test that fails if the rule is broken. Write those tests first and never weaken them. The numbers below are this file's own; the design numbers its rules differently, so when you write about a rule, name it.

1. **Never change an original.** Nothing in a pile is moved, renamed, rewritten or deleted, and nothing is written into a pile's folder.
2. **Nothing leaves the computer unless the owner switched it on** for that pile. With the outside service off, the program opens no network connection while it works.
3. **A guessed place or title is shown as a guess** and never enters a label or a hand-over folder until the owner confirms it. A date taken from the file's own date is used, and shown as unsure.
4. **What the owner typed is never overwritten** by the program.
5. **No recording is silently dropped.** A file that cannot be read stays listed, with the reason.
6. **No secret** in the repository, a log, an error message, an address, or a hand-over folder.
7. **The service listens on `127.0.0.1` only** and refuses requests without its token.
8. Text from files, transcripts and outside services is shown as text, never as HTML.
9. Everything works from the keyboard. Colour is never the only carrier of meaning.
10. Dependencies are pinned to exact versions, each with a published build for Apple-silicon Macs, Intel Macs and Linux.
11. **A real place name never stands as the place where the owner asked for a code name or for none:** not in a label, a folder name, a file name, or a place field of the record file. A recording whose title holds a real place name is held back until the owner changes it or says to send it as it is. The list linking code names to real places never leaves the program's own store unless the owner saves it themselves.

## Sensitive material

The owner's recordings are interviews and field recordings of real people.

- **Never ask for, accept or commit a real recording, transcript, label, place name, code-name list or key.** Not as a fixture, not as an example, not pasted into a session.
- The recordings are in Kazakh, Russian and English. Examples and test data in those languages are invented or come from openly licensed public sets, with the source and licence written beside them. Invented place names in examples are not the owner's field sites; do not ask what those are.
- The one thing from a real pile that may be shown to an agent is the counts-only report from `echos look` (design, stage 0).
- Audio used in tests is made by the tests (tones and silence, with tags written by the test). `.gitignore` refuses audio files everywhere except `format/example/`, which holds only audio made by a script. The slow test and the language trial are the one exception to "made by the tests": they fetch openly licensed public clips, check them against known hashes, and commit none.
- The fast tests use scripted stand-ins for the transcriber and the title writer. They never use the network. No test ever uses a real key.

## Commands

These are the only commands anyone should need, with exactly these names. None exists yet. **Creating the ones marked 0 is the first task of stage 0.** The two marked 1 arrive with the transcriber, in stage 1.

| Command | From stage | What it does |
|---|---|---|
| `pnpm install` | 0 | Install the page's dependencies |
| `pnpm setup:py` | 0 | Set up the service's Python environment |
| `pnpm check` | 0 | Everything that must pass before a commit: formatting, type checks, all fast tests |
| `pnpm test` | 0 | The page's unit tests |
| `pnpm test:py` | 0 | The service's tests |
| `pnpm e2e` | 0 | Tests that drive the real page against the real service, with the stand-ins |
| `pnpm report` | 0 | Write a plain-language summary of the test results to `reports/test-report.md` |
| `pnpm echos` | 0 | Run Echos, for example `pnpm echos look <folder>` |
| `pnpm test:slow` | 1 | The test that downloads a speech model and a few public clips and transcribes them. Never part of `pnpm check`. |
| `pnpm trial` | 1 | The language trial (design, section 10): public samples in Kazakh, Russian and English through each candidate model, with a report. Never part of `pnpm check`. |

Requirements: Node 22 and pnpm 10 for the page; Python 3.12 or 3.13 and `uv` for the service (the design's section 7.3 says why not a later Python yet). Setting up needs the npm and PyPI registries. After that, nothing needs the network except `pnpm test:slow` and `pnpm trial`.

The program must run on the owner's Macs (an Apple-silicon MacBook first, Intel Macs after) and on Linux, where agents and the automatic checks run.

## Layout

Planned. Stage 0 creates `service/`, `web/` and `docs/owner-checklist.md`. `format/` arrives with stage 2.

| Path | What it holds |
|---|---|
| `service/` | The Python service: finding files, reading tags, the work queue, transcription, titles, the rows, hand-over folders, the web interface the page talks to |
| `web/` | The page: TypeScript, React, Vite |
| `format/` | The record file's JSON Schema, and `format/example/`, one complete example hand-over folder |
| `docs/superpowers/specs/` | The design |
| `docs/superpowers/plans/` | One plan per stage |
| `docs/adr/` | Decision records |
| `docs/STATUS.md` | Where the work stands |
| `docs/owner-checklist.md` | What the owner checks by hand at the end of each stage (created in stage 0) |

## What an agent cannot check

- **The owner's real pile.** It is on their Mac and must stay there.
- **Importing into the workbench.** The workbench's Mac app runs only on the owner's Mac.
- **How well the speech models do on the owner's recordings,** in each language, and how long they take on each Mac. Only the owner can judge and time that.

For all of these, write the steps into `docs/owner-checklist.md` in plain language, say in `docs/STATUS.md` that the owner's check is pending, and do not call the stage finished until the owner reports back.

## Git

- Work on the branch your session gives you. If it gives none, make a branch; do not commit to `main`.
- `main` is the state the owner has approved. It changes only on the owner's word.
- Never force-push, and never rewrite history that is already pushed.
- End each commit message with the trailers your own session's instructions give you. Do not copy another session's. Apart from those trailers, do not sign files or commits with the name of the model or tool that wrote them.
- Do not open a pull request unless the owner asks.

## Other repositories

- **The workbench** is `MaquisChat/AlexandrineOxiana`. The design's section 4 lists what Echos relies on in it, with the commit it was read at. Read it when you need to; never change it from here.
- **This repository is under the GNU Affero General Public License, version 3 or later,** like the workbench (the owner's choice). Where the design asks for the workbench's rules, such as the naming rule, the marks on doubtful passages or the theme, copy them, and say in the copied file where it came from: the path and the commit. Do not add a licence header to every file; the workbench does not.
- Before adding a dependency, check that its licence is compatible with the AGPL, and add it to the list of licences.

## Notes for particular environments

- **Cloud containers that come with a browser already installed:** do not run `playwright install`. Pin `@playwright/test` to the version that matches the installed browser.
- **Model providers:** model names and interfaces change. Read the provider's current documentation before writing or changing an adapter.

# Where the work stands

Read this at the start of every session. Update it before you stop.

## Now

- **Stage:** none started. The design is a draft waiting for the owner's review.
- **Built so far:** nothing. The repository holds the design and these instructions only.
- **Branch:** `claude/youthful-hopper-1ng3un`. The repository was empty before it, so there is no `main` yet. The owner creates `main` when they approve the design.

## Next

1. **The owner reads the design** (`docs/superpowers/specs/2026-12-09-echos-audio-sorter-design.md`) and answers the questions in its section 14.
2. The design is updated with their answers and marked approved.
3. An agent writes the plan for stage 0 in `docs/superpowers/plans/`, then builds it: the commands in `AGENTS.md`, the automatic checks, and `echos look`.
4. The owner runs `echos look` on their real pile and passes back the counts-only report.

## Waiting for the owner

The seven questions in the design's section 14. In short:

1. Is approach A right (Echos writes a folder; you import it in the workbench yourself)?
2. What languages are spoken in the pile, and should titles be in English?
3. Which Mac, and which macOS?
4. Which outside services, if any, may recordings be sent to?
5. Is a place in a file name acceptable, or should sensitive piles use coded places?
6. Which licence?
7. Is "Alexandrine Echos" the name, and what happens to `AlexandrineAudioSort`?

Stage 0 can start once the design is approved (question 1). Questions 2 to 4 must be answered before stage 1's defaults are fixed, question 5 before stage 2, and question 6 before any code from the workbench is copied in.

## Not yet checked by anyone

- What the owner's phone recordings actually carry (recording time, place). Stage 0 finds out.
- That the workbench imports a hand-over folder as the design expects. The design's reading of the workbench comes from its code at commit `264fd93`, not from running it.

## Log

| Date | What was done |
|---|---|
| 2026-12-09 | Design written from the owner's conversation of 2026-11-24 to 2026-12-09. `AGENTS.md` and the repository's basic files added. Nothing built. |

# Pipeline

## 1. Project setup

```
<project>/
  BRIEF.md                 # channel, audience, the creator's structure, constraints, file map
  CREATOR-NOTES-R<n>.md    # the creator's notes per round, verbatim, all mandatory
  SKETCHREEL-GUIDE.md      # the language + command catalogue (copy docs/LANGUAGE.md from the Sketchreel repo)
  <video>.sketch           # the video (only the animator edits it)
  <video>-cut<N>.sketch    # backups before each rebuild
  frames/                  # validator output: sNN.png per scene + sheet.png
  crew/                    # every role's notes, scripts, reviews, fix lists
```

Sketchreel: clone `sketchreel` (the app is a single `index.html`) and use its `tools/validate.py`:

```bash
git clone https://github.com/pkalro/sketchreel && pip install playwright pillow && playwright install chromium
python3 sketchreel/tools/validate.py <project>/<video>.sketch --out <project>/frames/
```

Put the exact validate command in BRIEF.md so every subagent uses the same one.

## 2. Stage gates

| Gate | Pass condition |
| --- | --- |
| After Plan | Research has a fact bank with SOLID/HEDGE/DISPUTED tags, dates and source URLs; the director has a beat sheet that follows the creator's structure with a bridge question between every scene; marketing has a title, a 15-second promise and open loops. |
| After Script | No technical blockers left; the lay reviewer can answer the video's core questions in their own words; runtime estimate inside target; every line ≤ 20 words; arithmetic checked in Python and pasted as NOTE lines. |
| After Build | Validator clean; the animator has looked at the contact sheet and mid-scene renders of the hard scenes; every say line matches the script. |
| After Cut review | All blockers fixed; must-fix sync and clutter items fixed; the producer has looked at the sheet. |
| Ship | Loaded into Sketchreel; creator has the sheet + script; "before recording" checklist given (names to fill, live UI wording to check, news to re-check). |

## 3. Running a review round

1. Spawn the reviewers in parallel with the same inputs and a distinct lens each (see roles.md).
2. Wait for all of them. Read each report; open the files only where reports conflict.
3. Write `FIX-LIST-<round>.md`:
   - **Blockers** (accuracy, contradictions on screen).
   - **Say-line edits** (approved wording, each ≤ 20 words).
   - **Visual / sync / clutter** fixes with ids and line numbers.
   - **Decisions** on conflicts, citing the priority order.
   - **Targets** (validator conditions, runtime).
4. Send it to the builder (the writer for scripts, the animator for cuts) with "back up first, tag changes `# R<n>`, write `<ROUND>-CHANGES.md`, reply with timing, validator summary and anything declined".
5. Check declined items. Accept a decline only if it has a reason that ranks higher in the priority order.

## 4. Runtime

Set a target in BRIEF.md and let it move when the creator asks for more explanation ("clarity beats length"). Say-line speech at the chosen wpm is the floor: if the lines alone exceed the target, either cut lines or raise the target; trimming animation won't help. Tell the creator when the length grows and why.

## 5. Things that went wrong before (and the fix)

- **Freeze when loading a very long script** into the editor: Sketchreel batches input events now; if a fork of the app freezes, check for per-line input handlers.
- **Visuals landing seconds before the words** that name them: the editor times each say line with the app's parser and adds `wait`s; insist on this in every cut review.
- **Board text stronger than the voice** (e.g., "no known way" on screen vs "no known practical way" spoken): the technical reviewer checks every `text` command, not just `say` lines.
- **A toy example with two valid answers**: the writer must check uniqueness, not only that the intended answer works.
- **Reused boards leaking old names or regional examples** after a rewrite: grep the `.sketch` for every removed term.
- **Thumbnails passing metrics but rejected by the creator**: tidy ≠ enticing. Judge in a mock feed against real-looking competitors and show the creator options before polishing.

# Working in Sketchreel

Sketchreel is a single-file web app (`index.html`) that turns a text script into a hand-drawn whiteboard animation on a 1920×1080 board, with a Present mode for narrating live. Repo: `sketchreel` (see its README). Language reference: `docs/LANGUAGE.md` in that repo (copy it into the project as `SKETCHREEL-GUIDE.md` and point every builder at it).

## Script basics
- One command per line; `#` comment; a line starting with `+` runs at the same time as the previous line.
- `scene "Title" [font F] [theme dark] [bg grid|dots|plain] [hold S] [transition fade|cut|wipe|zoom] [keep id …]`. Each scene starts on a clean board unless it `keep`s ids.
- `at X Y` = centre. Give ids to anything you'll animate later; refer only to ids created earlier in the scene or kept.
- Narration: `wpm 160` at the top; `say "…"` before the visuals it goes with; `beat` before a reveal the presenter should land on a specific word (it waits for one extra press); `mark "…"` for editor cue points.
- Hard limits found in practice: filled circles render as outlines (use `●` text glyphs for solid dots); `scale` on a group scales each item in place, not the layout; long numbers can't `count` up (use static text).

## Present mode (how the creator records)
- **Line by line:** each `say` waits for Space/click/clicker. A line's drawing must finish inside its speech, or the creator has to wait ("Still drawing"). Deliberate pauses are fine.
- End of each scene waits before clearing the board.
- Keys: Space/Enter/PageDown next · → next scene · ←/PageUp restart scene · Shift+← previous · Home · P pause · Esc.

## Conventions the crew uses
- Script header comments: title, how to record, tag legend (`# R<n>`, `# SYNC:`, `# DIRECTOR:`, `# CALLBACK:`), colour key, stage positions for recurring characters.
- `# SYNC:` on every beat, naming the word to press on.
- Readable text ≥ 56 px; headlines 100–280; keep inside x 60–1860, y 40–1040; ≤ 3 focal groups.
- Back up before each rebuild (`<video>-cut<N>.sketch`).

## Validate
```bash
python3 <sketchreel>/tools/validate.py <video>.sketch --out frames/     # full check + frames + contact sheet
python3 <sketchreel>/tools/validate.py <video>.sketch --time            # timing only
```
It prints the app's problem count, per-scene timing, text overlaps, edge warnings and small text, and writes `frames/sNN.png` (final frame per scene) and `frames/sheet.png`. It only renders final frames: for hard scenes, also render mid-scene states (seek the timeline in Playwright) and look at them.

In a sandbox without Google Fonts, renders fall back to other fonts and text runs a little narrower than Kalam. Leave ~10% horizontal slack, or inject the fonts from npm (`@fontsource/kalam`, `@fontsource/instrument-sans`, `@fontsource/jetbrains-mono`) for screenshots.

## Delivering
- Add the finished script to the app's Examples (the `EXAMPLES` array in `index.html`; escape backticks, backslashes and `${`) or have the creator import the `.sketch` (Export → Import a script as a new video).
- Give the creator: the contact sheet, the final script, the runtime, and a "before recording" list (names to fill in, live UI wording to check on their machine, news to re-check).

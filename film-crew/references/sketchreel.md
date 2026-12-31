# Working in Sketchreel

Sketchreel is a single-file web app (`index.html`) that turns a text script into a hand-drawn whiteboard animation on a 1920×1080 board, with a Present mode for narrating live. Repo: `sketchreel` (see its README). Language reference: `docs/LANGUAGE.md` in that repo (copy it into the project as `SKETCHREEL-GUIDE.md` and point every builder at it).

## Script basics
- One command per line; `#` comment; a line starting with `+` runs at the same time as the previous line.
- `scene "Title" [font F] [theme dark] [bg grid|dots|plain] [hold S] [transition fade|cut|wipe|zoom] [keep id …]`. Each scene starts on a clean board unless it `keep`s ids.
- `at X Y` = centre. Give ids to anything you'll animate later; refer only to ids created earlier in the scene or kept.
- Narration: `wpm 160` at the top; `say "…"` before the visuals it goes with; `beat` before a reveal the presenter should land on a specific word (it waits for one extra press); `mark "…"` for editor cue points.
- Hard limits found in practice: filled circles render as outlines (use `●` text glyphs for solid dots); `scale` on a group scales each item in place, not the layout; long numbers can't `count` up (use static text).

## Icons (built into the app)
`icon ID KIND at X Y [size 120] [color C] [fill C] [weight W] [dur 0.8]`. `size` is the height; all kinds are line icons with one stroke weight.
- People and devices: `user` (bust), `chef`, `phone`, `laptop`, `chat` (bubble)
- Machines and places: `server` (2 units with lights), `rack` (3-unit cabinet = a replica or server group), `database`, `gpu`, `cloud`, `datacenter`
- System parts: `gateway` (front door), `balancer` (diamond with a 1→3 split), `shield`, `wrench`
- Objects: `doc`, `notebook`, `book`, `clock`, `mail`, `search`
- Older kinds: `lock unlock key check cross pin warning globe person bolt`

Things that other items move into (a queue, a box receiving tokens) stay boxes, with a small icon badge. If the app copy you have lacks a kind, check its LANGUAGE.md; the icon set may need porting from the channel's working copy.

## Light board and palette (channel house style since video 3)
`board light`, `bg plain` (white). Role colours, each AA-contrast on white; one meaning per colour per video, assigned by the director:

| Role | Hex | Typical use |
| --- | --- | --- |
| ink | `#1e1e1e` | gateways, load balancers, neutral structure |
| pink | `#c41d6a` | the user / client |
| blue | `#1971c2` | the main service and its database |
| orange | `#b85600` | heavy compute, expensive machines |
| violet | `#6741d9` | tools, side services |
| red | `#d42c2c` | safety / failure only |
| green | `#2e7d32` | what flows to the user |
| teal | `#087f74` | caches, reuse, saved work |
| gray | `#5f6672` | hedges, captions, source chips, arrows |
| spark | `#e67700` | brand underline in the outro only, never text |

On white: sweeps use a pale tint of the text's own colour (never white, which blanks letters); highlights use named colours (the app makes pastel marker tints); no neon glow, use a soft filled shape plus `pop`.

## Present mode (how the creator records)
- **Line by line:** each `say` waits for Space/click/clicker. A line's drawing must finish inside its speech, or the creator has to wait ("Still drawing"). Deliberate pauses are fine.
- End of each scene waits before clearing the board.
- Keys: Space/Enter/PageDown next · → next scene · ←/PageUp restart scene · Shift+← previous · Home · P pause · Esc.

## Conventions the crew uses
- Script header comments: title, how to record, tag legend (`# R<n>`, `# SYNC:`, `# DIRECTOR:`, `# CALLBACK:`), colour key, stage positions for recurring characters.
- `# SYNC:` on every beat, naming the word to press on.
- Readable text ≥ 56 px; headlines 100–280; keep inside x 60–1860, y 40–1040; ≤ 3 focal groups.
- Calm motion defaults and the creator's reading pace (lessons.md › Pacing). Set word-sync waits from his wpm, not the header `wpm`.
- Back up before each rebuild (`<video>-cut<N>.sketch`).

## Validate
```bash
python3 <sketchreel>/tools/validate.py <video>.sketch --out frames/     # full check + frames + contact sheet
python3 <sketchreel>/tools/validate.py <video>.sketch --time            # timing only
```
It prints the app's problem count, per-scene timing, text overlaps, edge warnings and small text, and writes `frames/sNN.png` (final frame per scene) and `frames/sheet.png`. It only catches text overlapping text, not text on icons, box edges or lines, and it only renders final frames: for hard scenes, also render mid-scene states (seek the timeline in Playwright) and look at them.

In a sandbox without Google Fonts, renders fall back to other fonts and text runs a little narrower than Kalam. Leave ~10% horizontal slack, or inject the fonts from npm (`@fontsource/kalam`, `@fontsource/instrument-sans`, `@fontsource/jetbrains-mono`) for screenshots.

## Delivering
- Add the finished script to the app's Examples (the `EXAMPLES` array in `index.html`; escape backticks, backslashes and `${`) or have the creator import the `.sketch` (Export → Import a script as a new video).
- Give the creator: the contact sheet, the final script, the runtime, and a "before recording" list (names to fill in, live UI wording to check on their machine, news to re-check).

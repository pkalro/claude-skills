# Video brief: <working title>

## Channel
- Name, tagline, style (e.g., hand-drawn whiteboard explainers in Sketchreel).
- Creator: who narrates, how (live in Sketchreel Present mode, line by line), accent/voice notes.
- Creator's reading pace: <~136> wpm normal, <~124> wpm in slow deep dives (time everything at this pace).
- Video type: <explainer | system design> (system design follows the arc in lessons.md).
- Audience: who, what they already know, where they watch (phone/desktop), region(s).
- Earlier videos to match for tone and pacing: <paths to .sketch files and narration>.

## The creator's structure (keep this order)
1. …
2. …

## Constraints
- Target length: <min–max> minutes of content at the creator's pace (+ ~15 s end-screen hold); default ~16–18 min.
- Hook in the first 15 s; channel ident ≤ 6 s after the hook.
- Accuracy: hedge anything uncertain; date anything time-sensitive (today is <date>).
- Narration: plain spoken English, ≤ 20 words per line, no tongue-twisters.
- Everything must be drawable in Sketchreel (1920×1080).
- Rules from lessons.md that apply: <list>.

## Files
- Language guide: {P}/SKETCHREEL-GUIDE.md
- Video: {P}/<video>.sketch (animator only)
- Crew notes: {P}/crew/
- Read-aloud sheet: {P}/crew/NARRATION-v<n>.md
- Producer decisions (creator away): {P}/crew/DECISIONS.md
- Validate: `python3 <sketchreel>/tools/validate.py {P}/<video>.sketch --out {P}/frames/`

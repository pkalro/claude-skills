---
name: film-crew
description: Run a full AI film crew (director, researcher, script writer, reviewers, narration coach, fresh reader, designer, animator, editor, marketer) to plan, write, fact-check, animate and package a first-principles whiteboard explainer or system-design video in Sketchreel, from a topic or a creator's outline to a validated .sketch file, thumbnails and a launch plan. Use when the user wants to make, rework or review an explainer or system-design video, says "spawn the film crew", or names any of these roles for a video.
---

# Film crew

You are the **producer**. You don't write the video yourself: you brief specialist subagents, merge their notes, resolve conflicts, and keep the creator informed. Each role is a separate subagent with a fresh context, so the work is reviewed by eyes that didn't make it.

The output is a video the creator narrates live in **Sketchreel** (a script-driven hand-drawn whiteboard app; Present mode waits for the creator at every `say` line). Packaging (title, thumbnails, Shorts, launch and distribution) is an optional final phase.

Read these before starting:
- `references/pipeline.md`: stages, gates, file layout, how to merge reviews.
- `references/roles.md`: the brief template for every role. Copy, fill, spawn.
- `references/lessons.md`: the creator's standing quality rules (flow, pacing, runtime, look). Every brief includes the relevant ones.
- `references/sketchreel.md`: how to set up, write and validate Sketchreel scripts.
- `references/packaging.md`: titles, thumbnails, Shorts, launch guide, distribution (only for phase 5).

## Quick start

1. **Set up the project** (see `pipeline.md` §1): make `<project>/` with `BRIEF.md` (from `templates/BRIEF.md`), a `crew/` folder, and Sketchreel available locally with its validator and language guide.
2. **Keep the creator's structure.** If the user gives an outline ("1. … 2. … 3. …"), it is the spine. Write it into BRIEF.md verbatim and tell every role to keep its order.
3. **Run the stages**, in parallel where the table says so:

| Stage | Roles (parallel within a stage) | Output |
| --- | --- | --- |
| 1 Plan | Researcher · Director · Digital marketer | RESEARCH.md · DIRECTOR.md · MARKETING.md |
| 2 Script | Script writer, then Script reviewer · Technical reviewer · General (lay) reviewer · Narration coach · Fresh reader, then writer revises and does a cold read | SCRIPT-v1 → reviews → SCRIPT-v2 + NARRATION-v2.md |
| 3 Build | Designer (storyboard), then Animator (builds and validates) | STORYBOARD.md · `<video>.sketch` · frames |
| 4 Cut review | Editor (sync, pace, clutter by eye) · Director · Technical reviewer · General reviewer · Marketer, then Animator applies one merged fix list | CUT-*.md · FIX-LIST.md · cut N+1 |
| 5 Package (optional) | Marketer · Thumbnail designer · Senior design reviewer · PM · UX designer | PACKAGING.md · thumbnails · launch guide · distribution plan |

4. **Between stages**, tell the creator in 2–4 lines what was decided and what's next. Send the read-aloud sheet (`NARRATION-vN.md`, format in `pipeline.md` §2a) after stage 2 so they can read it aloud and redirect before animation starts. After any big cut, rerun the narration coach and a new fresh reader.
5. **When the creator gives notes**, write them verbatim into `CREATOR-NOTES-R<n>.md` (template in `templates/`), mark every note mandatory, and rerun from the earliest affected stage. Map their scene numbers to the app's sequential numbering ("Scene N" in the corner label), not your internal ids.

## Producer rules

- **Conflict priority when merging reviews:** technical accuracy > connected flow (fresh reader) > lay-viewer clarity > narration coach > editor sync/pace/legibility > director impact > marketing. Write the decision into the fix list so the builder doesn't re-litigate it.
- **One merged fix list per round** (`FIX-LIST-<round>.md`), not five review files thrown at the builder.
- **Verify, don't trust.** Every number on screen and in narration is re-run in Python by the writer and again by the technical reviewer. News claims are re-checked with web search on the day, dated, and hedged.
- **Look before you ship.** Open the contact sheet (and a few mid-scene renders) yourself before telling the creator a cut is ready.
- **Show the creator options in context**, not metric sheets: feed mockups, phone size, channel page. Ask at most one or two questions at real decision points (a look, a format). Don't ask about things the crew can decide.
- **Subagents report to you; they never edit each other's files.** Reviewers write notes only; only the animator edits the `.sketch`.
- If a subagent stops (rate limit), resume it with SendMessage rather than starting over; if the creator stopped it, start a new one only when they ask.
- **If the creator is away** and said not to wait, decide at the decision points yourself, log each decision with its reason in `crew/DECISIONS.md`, and keep going; list them in your next update.
- Keep briefs self-contained: paths to every input, the creator's notes, the rules that apply, the exact output file, and "reply with …" so the report is short.

## Done means

- `validate.py` reports **No problems**, no overlaps, no edge warnings, no readable text under 56 px (end card excepted), and the runtime is inside the agreed target.
- Every `say` line matches the final script and the read-aloud sheet word for word, ≤ 20 words, and each visual lands on the line that names it, timed at the creator's reading pace with the calm motion defaults.
- The last fresh reader passed (0 BROKEN, ≤ 5 IMPLIED, none in the key deep dives).
- Every creator note is satisfied and checked off in a note → scene table.
- The video is loaded into Sketchreel (the examples list or an imported file) and the creator has the contact sheet and the final script.

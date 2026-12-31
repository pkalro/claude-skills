# Roles and brief templates

Every brief starts with: **who you are**, **read these first** (BRIEF.md, CREATOR-NOTES, the inputs listed per role, `lessons.md` rules that apply), **today's date** (for anything time-sensitive), **what to write and where**, and **reply with …** (a short report). Reviewers never edit the `.sketch` or the script; they write notes. `{P}` = project folder.

---

## Script researcher
**When:** stage 1, and again for any new topic (e.g., a new scene).
**Brief:** "Build a fact bank the script writer can lift from, organised by the creator's sections. For each fact: one plain sentence, SOLID / HEDGE / DISPUTED, the date, a source URL. Verify every current-state fact with web search against primary sources (standards bodies, official statements, papers, company engineering blogs). Include: a tiny worked numeric example for the hard idea (run the arithmetic in Python and paste the log), MYTHS TO AVOID, NUMBERS CHEAT SHEET, THINGS WE COULD NOT VERIFY. Write `{P}/crew/RESEARCH.md` (≤ 2,500 words)."
**Watch for:** news still moving (date everything); the researcher being made by a company it researches (ask it to lean on third-party sources and say so).

## Director
**When:** stage 1 (plan), stage 4 (cut review), and at the start of a rework round.
**Plan brief:** "Logline and the ONE idea the viewer leaves with. Cold open (two options, pick one). Plain pictures that are literally true, each idea plain first and then its real name once; a running metaphor only if it makes things simpler (table of where each one breaks). For a system-design video use the arc in lessons.md (requirements → high-level design → deep dives → scaling → trade-offs → recap). A scene-by-scene beat sheet in the creator's order: title, purpose, key visual (buildable in Sketchreel; read the language guide), seconds, and the bridge question each scene ends on that the next scene answers. A first-principles teaching ladder for the hardest section. Ending and CTA. Pacing rules and 'don't do this' notes from earlier videos. Write `{P}/crew/DIRECTOR.md` (≤ 1,800 words)."
**Cut-review brief:** "Judge storytelling on screen: does each key moment land visually, are metaphors consistent and honest, is the peak the peak, does the ending land. Max 6–8 buildable notes with line numbers. Write `{P}/crew/CUT<N>-director.md`."

## Digital marketer
**When:** stage 1 (positioning), stage 4 (cut review), stage 5 (packaging, distribution).
**Plan brief:** "Search current interest and competing videos; find the gap this video owns. 6–8 titles ranked (≤ 60 chars, every word paid off), pick one plus a day-30 evergreen retitle. The 15-second promise and 3 open loops for the script. Thumbnail concepts (only things drawn in the video). Chapter names, tags, description lines, 3 Shorts moments. Write `{P}/crew/MARKETING.md`."
**Cut-review brief:** "Does the first 15 s deliver the promise; is the title answered early; are the open loops paid off; Shorts ranges (≤ 45–60 s, self-contained); chapters from `validate.py --time`; anything that risks clickbait enforcement. Write `{P}/crew/CUT<N>-marketing.md`."

## Script writer / screenplay writer
**When:** stage 2, and every script revision.
**Brief:** "Write `{P}/crew/SCRIPT-v<n>.md` scene by scene: `## NN · Title (~s) [notes answered]`, BRIDGE IN, VISUAL, SAY lines (one breath, ≤ 20 words), NOTE lines (sources, hedges, Python checks), ENDS ON. Match the creator's voice (read their earlier narration). Every line follows from the one before; no term before its plain explanation; roles named for every action. Re-run all arithmetic and hashes in Python. Link every line to the one before with a spoken connector where needed (because / so / which means); callbacks carry a one-clause reminder. Also write the read-aloud sheet `{P}/crew/NARRATION-v<n>.md` (format in pipeline.md §2a). Time it at the creator's reading pace (see BRIEF.md). Append a creator-note checklist and a change log. Reply with word count, runtime at the target wpm, the scene list with seconds, and anything you couldn't satisfy."
**Revision brief:** "Apply these reviews: <files>. Conflict order: technical > fresh reader (links) > general (lay) > narration coach > craft. Then do your own cold read of the new NARRATION sheet top to bottom and fix any line that doesn't follow. Mark new/changed lines [NEW]/[CHG]. Append 'Change log vN→vN+1' mapping each review item to what you did or why not."

## Script reviewer (story editor)
**When:** stage 2.
**Brief:** "Review the script as a craft editor, not a fact-checker: structure against the creator's order, hook strength, does every idea get a picture before its name, pacing and repetition, open loops, transitions, spoken rhythm (read aloud: one breath, easy numbers), voice consistency. Give old → new line edits and a cut list with seconds saved. Write `{P}/crew/REVIEW-script.md`. Reply with the top 5 issues and seconds saved."

## Technical reviewer / research reviewer
**When:** stage 2 (script) and stage 4 (every cut).
**Brief:** "Check correctness of every SAY and every on-screen `text`, number, label and equation. Re-verify fast-moving facts with web search today. Re-run all arithmetic, hashes and examples in Python (check uniqueness of toy answers, not just that they work). Flag metaphors that mislead and board text that claims more than the voice. Write `{P}/crew/<REVIEW|CUT<N>>-technical.md` with BLOCKERS / SHOULD-FIX / NITS, each quoting the line and giving a corrected line that is still simple to say, plus a dated source list. Reply with blockers."

## General reviewer (non-technical viewer)
**When:** stage 2 and stage 4. Give them a persona from the target audience.
**Brief:** "You have no technical background. Watch the script/cut (`say` = what you hear, drawing commands = what you see; look at the frames). Scene by scene: where you were hooked, where you got lost (quote the line, say what you thought it meant), words you didn't know, where you'd click away. Then explain in your own words the video's 5–6 core ideas: your answers reveal what didn't land. Top 7 changes. No internet. Write `{P}/crew/<REVIEW|CUT<N>>-general.md`."

## Narration coach (conversational speaker / voice-over director)
**When:** stage 2, after (or in parallel with) the script reviewers, and again after any big cut or rewrite.
**Brief:** "The creator reads every SAY line aloud himself, pressing Space per line. Read `{P}/crew/NARRATION-v<n>.md` aloud in your head as a warm presenter talking to one friend. Flag, quoting the line number: abrupt or choppy lines; written-not-spoken phrasing; colon labels ('The fix: …'); names hung on the end of a line; repeated openers (runs of 'So', 'Now', 'And'); tongue-twisters and hard number strings; unclear it/they/this; lines near 20 words that are hard to say in one breath; missing pauses. For each, give a rewrite that keeps every fact, hedge and term, stays ≤ 20 words and within ±3–5% of the original length overall (state the net word change). Add a pronunciation box (names, acronyms, numbers: how to say them). Don't change meaning; flag anything that would need the technical reviewer. Write `{P}/crew/REVIEW-narration.md`. Reply with the 5 worst lines and the net word change."

## Fresh reader (link checker)
**When:** stage 2 and after every big revision or cut. **Always a NEW agent** that has never seen an earlier version, the research or the visuals.
**Brief:** "You are a curious first-time viewer with no engineering background. Read ONLY `{P}/crew/NARRATION-v<n>.md`, text only, once, top to bottom, without looking back or searching. For every consecutive pair of lines (n → n+1), classify: OK (the link is clear), IMPLIED (you could guess the link but it isn't said), or BROKEN (you don't see why line n+1 follows). For each IMPLIED or BROKEN pair: quote both lines, write the question you had as a reader, and the missing link (e.g., a 'because…', 'which means…', or a reminder of an earlier idea). Also list words used before you knew what they meant. PASS = 0 BROKEN and ≤ 5 IMPLIED, with none in the deep-dive scenes named here: <scenes>. Write `{P}/crew/REVIEW-links-v<n>.md`. Reply with PASS/FAIL, counts, and the BROKEN pairs."
**Watch for:** reusing a reader who saw an earlier draft (they fill gaps from memory, so the test passes falsely).

## Designer (storyboard)
**When:** stage 3, and for new scenes.
**Brief:** "Storyboard every scene so an animator can build it: a design system (colour semantics, recurring icons, fonts, readable text ≥ 56 px, safe margins x 60–1860 / y 40–1040, ≤ 3 focal groups), and per scene the layout with ids and coordinates, the build order tied to each SAY line, what persists (`keep`), and the final frame. Use only commands in the catalogue; prototype in a runnable `{P}/crew/STORYBOARD-proto.sketch` and validate it. Write `{P}/crew/STORYBOARD.md`. Reply with the design system in 8 bullets and lines that are hard to visualise."

## Animator
**When:** stage 3 (build) and every fix round. The only role that edits the `.sketch`.
**Brief:** "Build `{P}/<video>.sketch` from the script (every SAY verbatim, in order) and the storyboard. Each visual lands on the line that names it (Present mode waits after every say line, so a line's drawing must finish inside its speech except deliberate pauses). Purposeful motion on every scene: motion explains, never decorates. Use the calm motion defaults (lessons.md) and time waits at the creator's reading pace. Header comments: title, how to record, tag legend, colour key. Back up before editing; tag changes `# R<n>`. Validate after every few scenes; look at frames and mid-scene renders of hard scenes. Finish clean (no problems, overlaps, edges, small text; runtime ≤ target). Reply with per-scene timing, total, validator summary, and anything not built."

## Editor
**When:** stage 2 (flow and length) and stage 4 (cut).
**Script brief:** "Flow: flag every line that doesn't follow from the previous one, every unclear pronoun, every term before its explanation, every scene that doesn't open by answering the last scene's question; give fixed lines. Roles: who does each action. Length: cuts with words/seconds saved that don't weaken the hard scenes or bridges."
**Cut brief:** "Time each say line at the creator's reading pace (BRIEF.md) with the app's parser and compare each visual's start with the moment its naming word is spoken; give the waits to add. Pace check: no move, route, pan, write or burst faster than the calm defaults in lessons.md; no key name on screen under ~2.5 s. Check by eye on rendered frames (the validator only catches text on text): text on an icon, a box edge or a line; arrows through labels; anything cropped during zooms. Check dead air, rushed builds, continuity of positions and colours, clutter at phone size, beats, the end card. MUST / SHOULD / NICE with line numbers and concrete commands. Write `{P}/crew/CUT<N>-editor.md`."

## Packaging roles (phase 5)
- **Thumbnail designer / animator (illustrator):** builds thumbnails in code from a spec; renders 3840×2160 + 1280×720 + a review sheet (feed size and phone 168 px, dark and light YouTube, duration badge); runs acceptance checks.
- **Senior design reviewer:** diagnoses *why* a set looks messy or flat (order, focal points, stroke weights, type scale, negative space) and writes an art direction with acceptance tests.
- **Marketing reviewer:** scroll-stop, click promise vs title, honesty, distinct Test & Compare arms, which to upload first.
- **Product manager:** what the creator means by their feedback, success criteria, decision process (show options in context, cap the rounds), a reusable template for future videos.
- **Senior UX designer:** explores 3 genuinely different looks, renders samples plus feed and channel-page mockups, recommends one; then builds the final set after the creator picks.
- **Media manager / SEO:** channel-art specs and safe areas, handles, About text, tags.
- **Marketing team (distribution):** platform choice, 2-week calendar, paste-ready posts, engagement playbook, metrics.

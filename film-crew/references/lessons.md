# Lessons: the creator's standing rules

These came from the creator's notes on videos 1–3. Put the relevant ones in every brief. Update this file when a new round of notes adds a rule.

## Story and narration
1. **First principles, simplest terms.** Every idea starts from something a curious non-expert already knows, then builds one step at a time. If a step needs math, add more short lines rather than denser ones.
2. **Connected flow is the top rule.** Every sentence connects to the one before it, and the link is *said*, not left to read between the lines: because / so / which means. Each scene opens by answering the question the last one ended on and restates enough to stand alone. Callbacks carry a one-clause reminder ("the cache, our shelf of saved answers, …"). No "it"/"this" without a clear referent. A cold first-time reader must find no BROKEN links (see the fresh reader role).
3. **Explain before you name.** A term (qubit, hash, lattice, algorithm, byte) gets a plain explanation or a picture first, then its name. Say the name of a famous idea explicitly ("this loop-finding trick is Shor's algorithm").
4. **No unexplained numbers.** Every number said or shown is explained, or it goes. If the creator wouldn't understand a step himself (e.g., "45 × 91 + 1"), find a gentler path.
5. **Roles are always explicit.** Who sends, who receives, who locks, who unlocks, who signs, who verifies, who attacks. Same names, same colours, same screen positions all video.
6. **One breath per line.** `say` lines ≤ 20 words, easy to read aloud, numbers easy to say.
7. **Plain idea first, then the real name once.** Prefer pictures that are literally true. Avoid a long running metaphor (e.g., a kitchen for a whole system) when it makes things trickier; drop any analogy that needs explaining. **Analogies must be true to the idea** and universal: no region-specific names, currencies, foods or institutions unless the creator asks. Check each analogy against the technical point; drop any that mislead.
8. **Each analogy once, then reuse it.** Don't pile up competing pictures for the same thing (e.g., the private key as "two numbers", "a good map" and "an address" in one scene).
9. **Recaps** ("so far…") after hard stretches, not after every scene, and they introduce nothing new. Too many recaps, "So…" openers and bridge questions become padding.
10. **Remove what's random or repetitive,** even if it's newsy. The creator would rather lose a scene than have one that doesn't follow.
11. **Clarity beats length, but runtime is disciplined.** Run longer only where the hard parts need it, and tell the creator. Target ~16–18 min: the creator found 26 min "too damn long". Cut basics hardest; keep the slow deep dives.
11a. **Spoken, not written.** No colon labels ("The fix: …"), no names hung on the end of a line, varied openers, no tongue-twisters. The narration coach checks this.

## System-design videos
- **Arc:** the question (cold open) → requirements (functional and non-functional, a checklist that ticks as scenes meet items) → high-level design (the boxes) → walk the boxes → slow deep dives on the hard parts → scaling out → trade-offs → recap (one request walking the blueprint).
- **Map check-ins:** say the route through the system up front, then short check-ins ("Next box: …") so the viewer always knows where they are.
- The deep dives are the most important bit: simplest words, slowest pace, most room.

## Pacing
- **Time at the creator's reading pace:** ~136 wpm normal, ~124 wpm in slow deep dives. The app's default runs ahead of his voice.
- **Calm motion defaults:** moves = distance ÷ 900 px/s, 0.9–1.6 s (nudges < 150 px 0.6 s; a group shares one duration); route legs ≥ 0.6 s (0.9 s over 500 px), ≤ 2 travelling tokens per line; pan/zoom ≥ 1.4 s; `sweep`/`stretch` 1.0 s; `count` 1.8 s; text write = chars ÷ 20, 0.5–1.4 s; bursts of 4+ items in ≤ 6 waves of 0.25 s; no `shake`, use one group `pop`.
- **Nothing that matters flashes by:** anything that appears then goes stays ≥ 1.5 s and fades over 0.4 s; key names and source chips stay ≥ 2.5 s (and ≥ 0.3 s per word).
- Each visual lands on its word, never more than 0.45 s late; no line's drawing outlasts its speech plus its pause.

## Accuracy and honesty
12. **No confidence stamps** (PUBLIC / TYPICAL / GUESS confused the creator). Use one honest line early on ("companies publish some of this; the rest is how such systems are usually built"), small dated gray source chips for company facts, and spoken hedges ("likely", "often"). Don't dwell on which company publishes what.
12a. **Hedge and date anything time-sensitive.** Never state an unconfirmed claim as fact; never give a predicted year as fact; say "as far as anyone knows", "by current estimates".
13. **Board text never claims more than the voice.**
14. **Toy examples must be unique and correct.** Verify in Python; show the check in the script notes.
15. **Never overclaim the hook.** The title asks a question the video answers honestly early on.

## Visuals
16. **Readable on a phone:** text the viewer must read ≥ 56 px on the 1920×1080 board; ≤ 3 focal groups at once; safe margins.
16a. **Light board, line icons, AA contrast.** White plain board; built-in line icons (one weight) for people, machines and system parts; every role colour AA-contrast on white (palette in sketchreel.md). No text on an icon, box edge or line; no arrow through a label; nothing cropped during zooms. Check by eye: the validator only catches text on text.
17. **Colour means one thing all video** (e.g., blue = public, green = private/correct, red = unknown/attacker, amber = brand accent or one special idea). Write the key in the script header.
18. **Motion explains, never decorates.** The aha moments get the biggest staging (a zoom, a snap, a reveal under each digit).
19. **Each visual lands on the word that names it.**
20. **Outro:** reuse the channel's outro (lockup + comments ask + sign-off) and hold ~15 s for YouTube end-screen elements. No "next video" teases unless the creator wants one.

## Packaging
21. **Every thumbnail element appears in the video.** No broken/cracked locks or "BROKEN/SOLVED" words unless the video says so. Watch YouTube India's clickbait enforcement.
22. **Thumbnails: one picture, one phrase, one accent,** but not flat: a lit board, a hero with weight and glow, a visible tension (threat vs defence, check vs solve), designed type. Show options in a mock feed and on the channel page before polishing.
23. **Shorts never clip lines that read as overclaims out of context.**

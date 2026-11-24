# Presentation notes — Bank_Data, 5 minutes

Talking points only; not published (the deck at `docs/slides/index.html` has no
speaker notes in it). ~1 minute per slide.

## 1. For whom, and why

Open with the promise, word for word: "By the end of this, you'll know how to tell
when a bank's own regulatory filings disagree with each other — and see both figures
instead of one falsely confident number." Then: who it's for (analysts, students,
anyone comparing European bank risk and capital figures) and the problem (the same
bank reports the same figure through several regulatory channels — financial
statements, stress tests, Pillar 3 disclosures — and they don't always match).
Land on: this project doesn't pick one number and hide the rest.

## 2. The demo

Walk the three real screenshots left to right: click banks on the map to build a
basket (up to 6), pick which financial/regulatory concepts to compare, get a sourced
results table with a CSV export. Say explicitly that every figure in that table comes
from calling the real package functions precomputed offline — nothing here is
reimplemented for the slide.

## 3. Why it works

Point at the amber cell again — same Erste Group RWA figure from slide 2, €149.7bn vs
€147.5bn. Say this is the one check that's mine, not the agent's: a known-answer test
that asserts both provenance-tagged values survive, never silently merged into one.
Read the assert lines off the slide if useful. This is the repeat of the main point —
say it a second time in different words: "the point isn't that the numbers match, it's
that the tool never lets you forget when they don't."

## 4. What I learned

Tell it as a before/after, not an apology: the dashboard and its precompute script
lived only on my own machine until a code review on HW7/8 asked where they were. Name
what that forced: committing every input, inlining the base64 image dependencies,
making the dashboard regenerate from a clean clone alone. Close with the one line:
next time, commit runnable artifacts as I build them, not after a reviewer asks.

## 5. What's next

Three items, each clearly labeled "not built": more of the 114 scraped P3DH templates
(only 4 wired), a DuPont-style ratio decomposition (deprioritized this term for data
coverage), and German ESEF coverage (filings exist but sit behind a real CAPTCHA —
a deliberate access control, not a bug). Don't apologize for the scope — it's a stated
term-boundary, not something missed.

## Closing (not one of the 5, don't spend time here)

Point at the link, say it once: esst-prog2.github.io/Bank_Data.

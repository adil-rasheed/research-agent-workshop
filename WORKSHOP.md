# WORKSHOP.md — running the method as a hands-on session

A facilitator's runbook for a workshop built on this kit (README.md,
AGENTS.md, SKILLS.md). Participants experience founding a research project
with an AI agent — the sharpening, the honesty rules, and the discovery of
what stays human — on an idea from **their own field**.

The workshop teaches the *rules*, not the subject. Nobody finishes research
in an afternoon; everybody leaves with a sharpened question, a phased plan,
one computed micro-result, and one figure that carries its own proof.

---

## 1. Outcomes to promise

By the end, each pair has, in a real git repository:

1. `CONCEPT.md` — their vague idea, plus 2–3 AI-proposed sharpenings and the
   one **they** chose (with a sentence on why);
2. `literature/REVIEW.md` — a fly-by literature scan: the 5–10 nearest works,
   each summarised in its own file, and a one-paragraph **gap statement**;
3. `IMPLEMENTATION_PLAN.md` — 3–5 work packages, each with a measurable
   acceptance test;
4. one micro-result: a `compute_*.py` script, its JSON manifest, and a test;
5. one stamped figure: a plate whose panel names the check that backs it;
6. a written answer to the closing question: *"which decisions did the AI
   make, and which did you make — and could those have been swapped?"*

Outcome 6 is the actual point; 1–5 exist to make it concrete.

## 2. Formats

| Format | Length | Gets through | Best for |
|---|---|---|---|
| Taster | 90 min | /concept + /literature, demo of the rest | department meetings |
| Sprint | half day (4 h) | /concept → /literature → /plan → /result → /plate | the real thing |
| Founding day | full day | sprint + /floor + /claims-audit + article skeleton | project kick-offs |

The agenda below is the half-day sprint; the taster is blocks A–B plus a
15-minute live demo of C–D on the facilitator's machine; the full day appends
blocks E–F.

## 3. Prerequisites

**Participants (send one week ahead):**
- Laptop with Claude Code (or equivalent agent) installed and logged in —
  verified by running one prompt before the workshop, not during it. Web
  search must work from the agent (needed for the literature block); test
  with "search the web for today's date at NTNU" beforehand.
- **One vague research question from your own work**, written as a single
  sentence. Vagueness is required; "can we use AI for X?" is fine. This is
  the workshop's fuel — no idea, no seat.
- Basic terminal comfort in at least one member of each pair.

**Facilitator:**
- A copy of this workshop folder per pair (git host, USB, or the zip); pairs copy `template/` as their project.
- The case-study slide deck (the Aquarell story) as the opening.
- A completed reference repo of your own to show at each checkpoint —
  participants calibrate against a finished example, not an abstract rule.
- Room setup: pairs (driver + navigator, swapping each block). Pairs beat
  solos: one person steers the agent, the other watches the *method*.

## 4. Agenda — half-day sprint

### Opening (20 min) — the case study
Tell the Aquarell story from the deck: three hunches → sharpened question →
three days → the model that asked for a painter. Land the two ideas the
exercises depend on: **the sharpening move** and **figures that carry their
proof**. Then: "you will now do the same arc, in miniature, on your own idea."

### Block A (35 min) — /concept: sharpen the question
Each pair copies the template, opens `AGENTS.md` and `SKILLS.md`, and runs
the /concept procedure on their sentence. Suggested first prompt:

> Read AGENTS.md and SKILLS.md. My vague question is: "…". Run /concept:
> propose 2–3 sharpened, answerable forms, tell me what each would let us
> compute this week, and ask me to choose. Do not choose for me.

**Facilitator watch-fors:** pairs accepting the agent's first framing without
pushback (make them reject at least one option and say why); questions
sharpened into pure engineering tasks (steer back to "what would this
*prove*?"). **Checkpoint:** each pair reads their chosen question aloud —
one sentence, no jargon. The room votes: answerable or still vague?

### Block A′ (30 min) — /literature: place the question, on the fly
Pairs run the /literature procedure on their chosen question: the agent
searches, writes one summary file per relevant work into `literature/`, and
produces `literature/REVIEW.md` ending in a one-paragraph **gap statement**.

**Watch-fors:** citations the agent cannot verify (they must be marked
`[UNVERIFIED]` — make pairs actually check one reference each by opening it);
pairs whose question turns out to be already answered (celebrate — that is
the literature review working; they rerun /concept with the new knowledge,
which is exactly what happens in real research). **Checkpoint:** each pair
reads only their gap statement aloud. The room asks: "would a reviewer agree
this is open?"

### Block B (25 min) — /plan: gates, not features
Prompt pattern:

> Run /plan on CONCEPT.md. 3–5 work packages max. Every package gets an
> acceptance test I could check pass/fail without trusting you.

**Watch-for:** acceptance tests that are vibes ("model works well"). The fix
is the question "what number, compared to what?" **Checkpoint:** pairs swap
laptops and try to find an AT in the neighbour's plan that cannot actually
fail. Any found gets rewritten.

*Break (15 min) — pairs swap driver/navigator.*

### Block C (55 min) — /result: one computable micro-slice
Each pair picks the smallest computable slice of WP-1 — a toy version is
explicitly allowed (synthetic data, a 1-D version, a 10-line model). The
agent writes `compute_*.py` emitting a JSON manifest, plus one property test.

**The rule to enforce hard:** every number the pair will later mention lives
in the manifest. If a pair's agent prints results only to the console, stop
them and have it re-emit as JSON — this is the habit the block exists for.
**Checkpoint:** `pytest` green and a manifest file opened and read aloud.

### Block D (45 min) — /plate: the figure that carries its proof
The agent makes one figure from the manifest, with the stamp: a green
"✓ <named check>" caption for what is validated, a red "≈ …" for anything
merely illustrative. Then the fresh-eyes pass: render, look, fix one visual
defect, re-render.

**Checkpoint — the gallery:** every plate on the projector for 30 seconds
each. The room asks exactly one question per plate: *"what does the stamp
say, and do you believe it?"*

### Closing (30 min) — the debrief that is the actual workshop
Each pair writes (5 min, in `NOTES.md`) then shares (1 min each):

1. Which decisions did the AI make? Which did you make?
2. Where did it try to please you instead of telling the truth — and what
   rule caught it (or should have)?
3. What in your project can only you supply? (data access, domain judgment,
   a practice, an instrument, accountability)
4. Will you keep this repo alive next week? What is WP-1, for real?

Close on the theme: in the case study, the model itself computed the reason
it needed the human. Ask the room where that boundary sits in *their* fields.

## 5. Full-day extensions

- **Block E — /floor (45 min):** each pair asks "what is my model's own error
  bar, and which of my planned claims fall below it?" Even a crude
  two-resolution or two-seed comparison changes how people phrase claims.
- **Block F — /claims-audit (45 min):** pairs audit *each other's* repo:
  hand-typed numbers, unstamped panels, ATs that cannot fail. Auditing
  someone else's work teaches the rules better than following them.

## 6. Failure modes and fixes

| Symptom | Fix |
|---|---|
| Agent races ahead, builds for 20 min unwatched | Have the navigator read AGENTS.md §3 aloud; add "ask before each new file" for one block |
| Pair polishes code instead of following the arc | Timebox visibly; the deliverable is the arc, not the software |
| Idea too big to slice | Facilitator's line: "what is the 1-D, synthetic-data, 10-minute version?" — there always is one |
| A result comes out negative or null | Celebrate it publicly and point at /negative-result — this pair got the *best* outcome |
| Login/install problems at start | The pre-verified-install rule exists for this; spare seat with a prepared machine |
| Someone came without an idea | Pair them as navigator with an idea-haver; they audit in block F |

## 7. After

- Collect every repo (or their `CONCEPT.md` + plate) into a shared space —
  the workshop's harvest is a portfolio of sharpened questions.
- Follow up at two weeks: which WP-1s actually ran? That number is the
  honest measure of the workshop.
- Feed recurring confusions back into AGENTS.md / SKILLS.md — the kit is
  itself under the same rule: revise it when reality disagrees.

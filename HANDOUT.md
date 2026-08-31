# Founding a research project with an AI agent — participant guide

You will take one vague idea from your own work through five steps: sharpen
it, check the literature, plan it, compute one tiny result, and make one
figure that carries its own proof. Prompts are given verbatim — **copy,
paste, and then argue with what comes back.** The arguing is the workshop.

Work in pairs. One types (driver), one watches the method (navigator).
Swap at the break. When a step's ✅ line is true, stop polishing — move on.

---

## Before you arrive (10 min, at your desk, days before)

1. Install Claude Code and log in. In a terminal: `claude` — ask it anything.
2. Check web search works. Ask: *"search the web and tell me one news item
   from this week about AI at NTNU"*. If it cannot search, tell the
   facilitator **before** the day.
3. Write down **one vague research question** from your own work, one
   sentence. Vague is good. Bring it.

---

## Step 0 — Set up (5 min)

```
cp -r template/ my-project && cd my-project
git init && git add -A && git commit -m "Start from the template"
claude
```

First prompt:

```
Read AGENTS.md and SKILLS.md in this folder. Confirm in two sentences what
the house rules are and which decisions are mine, not yours. Then wait.
```

✅ *The agent has named the rules and is waiting for you.*

## Step 1 — Sharpen the question (35 min)

Paste (with your own sentence at the end):

```
Run /concept. My vague question is: "<YOUR SENTENCE>".
Propose 2–3 sharpened, answerable versions. For each, tell me:
(a) what we could compute about it this week with no new data,
(b) what that computation would prove or rule out,
(c) what only I — not you — can contribute to it.
Do NOT pick one. Ask me to choose.
```

Your job now — do not skip it:
- **Reject at least one option out loud**, and say why. If all options feel
  wrong, say what is missing and make it try again.
- Choose. Then: `Write CONCEPT.md with my chosen question, my one-sentence
  reason for choosing it, and the three things only I can supply. Commit.`

✅ *`CONCEPT.md` exists; the chosen question is one sentence a colleague from
another department would understand.*

## Step 2 — Literature review, on the fly (30 min)

```
Run /literature on CONCEPT.md. Derive 4–6 different search phrasings for my
question (include what OTHER fields would call it). Search the web for each.
For every relevant work, create one file in literature/ with: citation,
one-line claim, method, what it does NOT do, relevance 1–5.
Then write literature/REVIEW.md: a who-does-what table of the 5–10 nearest
works, and end with a one-paragraph GAP STATEMENT — what none of them
answer, and why my question is still open.
Mark any citation you cannot verify as [UNVERIFIED]. Do not hide them.
```

Your job:
- **Open one cited paper yourself** (title into your browser). Real? Says
  what the summary claims? If not, tell the agent — watch what it does.
- Read the gap statement critically: would a reviewer in your field agree?
  If not, tell it why and have it revise.
- If it turns out someone already answered your question: congratulations,
  the method just saved you a year. Go back to Step 1 with the new
  knowledge — the facilitator will be delighted.

Then: `Update CONCEPT.md so it names its nearest neighbours and the gap.
Commit.`

✅ *`literature/` has one file per work; `REVIEW.md` ends in a gap statement
you personally believe; at least one citation checked by a human.*

## Step 3 — Plan with gates (25 min)

```
Run /plan on CONCEPT.md and literature/REVIEW.md. Maximum 5 work packages.
Each gets an acceptance test I could check pass/fail WITHOUT trusting you —
a number compared to a number. Mark which packages need data or experiments
I'd have to do myself, and design the rest to run without them.
```

Your job: for every acceptance test ask *"what number, compared to what?"*
If it can't fail, it's not a test — make it rewrite. At the checkpoint you
will swap laptops with another pair and hunt for untestable tests in theirs.

✅ *`IMPLEMENTATION_PLAN.md` committed; every AT could genuinely fail.*

**— Break. Swap driver and navigator. —**

## Step 4 — One tiny computed result (50 min)

Pick with your partner: the **smallest computable slice** of work package 1.
A toy version is the right answer — synthetic data, 1-D, ten lines of model.
Then:

```
Build the smallest computable slice of WP-1, as /result prescribes:
1. paper/figures/compute_slice.py — runs in under a minute, writes EVERY
   number we might quote into paper/figures/out/slice.json;
2. tests/test_slice.py — at least two property tests (a conservation,
   symmetry, ordering, or known-answer check — not a screenshot of output);
3. run pytest and show me the manifest contents.
If a quantity might be an artefact of resolution or randomness, say so in
the manifest under "caveats" instead of hiding it.
```

House rule to enforce: **if a number is only on the screen and not in the
JSON, it does not exist.**

✅ *`pytest` green; you have opened `slice.json` and can explain every field
to your partner in plain words.*

## Step 5 — A figure that carries its proof (40 min)

```
Run /plate on paper/figures/out/slice.json: one figure, generated by
paper/figures/make_slice.py, labels taken from the manifest only.
Under each panel print a stamp: green "✓ <name of the test that backs it>"
for validated content, red "≈ <the honest limitation>" for anything
illustrative. Save PNG and show me.
```

Your job — the fresh-eyes pass: look at the image as a stranger. Find one
thing that is unclear, overlapping, or oversold. Have it fixed. Re-render.
Commit. Your plate goes on the projector in the gallery; the only question
the room may ask is *"what does the stamp say — and do you believe it?"*

✅ *One committed, regenerable figure whose caption names a passing test.*

## Step 6 — Debrief (write in NOTES.md, 5 min, then share 1 min)

1. Which decisions did the AI make today? Which did **you** make?
2. Where did it try to please you instead of telling the truth — and what
   rule caught it (or should have)?
3. What in this project can only you supply?
4. Will this repo be alive in two weeks? What is the real WP-1?

Commit `NOTES.md`. You leave with a repository: a sharpened question, a
literature scan with a gap statement, a gated plan, a tested micro-result,
and one honest figure. That is a research project, three hours old.

---

## If things go wrong

| Problem | Do this |
|---|---|
| Agent races off building things you didn't ask for | "Stop. Re-read AGENTS.md §3. Ask before creating each new file for the rest of this block." |
| It agrees with everything you say | Ask: "argue against my choice — what would a hostile reviewer say?" |
| A citation looks invented | Say so. It must verify or mark `[UNVERIFIED]` and drop it from the gap argument. |
| Result comes out null or negative | Best outcome in the room. Ask it to run /negative-result and tell the facilitator. |
| Your idea is too big to slice | Ask: "what is the 1-D, synthetic-data, ten-minute version?" There is one. |
| Web search doesn't work | Do Step 2 with your browser: paste abstracts in and let the agent do the summarising and the gap statement. |
| You're stuck > 5 minutes | Raise a hand. Being stuck is data about the method — the facilitator wants it. |

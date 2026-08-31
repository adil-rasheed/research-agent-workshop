# SKILLS.md — named procedures

Repeatable workflows the agent runs on request ("run /concept", "do a
claims-audit"). Each skill states its trigger, steps, and the artefact it must
leave behind. They can later be promoted to real slash-command skill files
(`.claude/skills/<name>/SKILL.md`); until then, this file is their home and
the agent follows them directly.

Ordered as a project actually unfolds.

---

## /concept — sharpen a vague idea

**Trigger:** a new idea, or dissatisfaction with the current question.
**Steps:** restate the vague question; generate 2–3 sharpened, *answerable*
forms (prefer "what does this map/process destroy, preserve, and make
recoverable?" shapes over yes/no shapes); for each, say what could be computed
this week and what it would prove; identify the practitioner-locked core and
the named insights the human brings. **Human chooses.**
**Leaves behind:** `CONCEPT.md` (versioned: v1, v2, …) with the chosen
question, thesis sentence, insights, and moat.

## /literature — place the question in the field, fast

**Trigger:** a chosen sharpened question exists; run before /plan so the plan
targets a real gap. Also rerun before /article for the bibliography.
**Steps:** derive 4–6 search phrasings from the question (method names, the
phenomenon, adjacent fields' vocabulary — the nearest work often uses
different words); search the web / scholarly sources for each; for every
relevant hit write one summary file in `literature/` with a fixed header
(citation, one-line claim, method, what it does NOT do, relevance 1–5);
then write `literature/REVIEW.md`: the 5–10 nearest works, a
who-does-what table, and — the actual product — **the gap statement**: one
paragraph on what none of them answer and why the sharpened question is
open. Verify citations exist (title+authors resolvable); anything
unverifiable is marked `[UNVERIFIED]`, never silently kept. Finish by
proposing any edit the gap forces on `CONCEPT.md` — including "someone has
done this", which is a finding, not a failure.
**Leaves behind:** `literature/` (one file per work, the corpus pattern) and
`literature/REVIEW.md` with the gap statement; `CONCEPT.md` updated to cite
its nearest neighbours.

## /plan — phase the build

**Trigger:** an accepted concept.
**Steps:** decompose into phases (P1 deterministic core → P2 learned/stochastic
parts → P3 scale/comparison machinery → P4 application layer, adapted to the
title); define work packages `Pn.m` and, for each phase, *acceptance tests*
`AT-n.m` phrased as measurable pass/fail statements; mark which WPs are
blocked on physical data and design everything else to be buildable without it.
**Leaves behind:** `IMPLEMENTATION_PLAN.md`; the AT list mirrored into test
names as they are implemented.

## /adr — record a decision

**Trigger:** any hard-to-reverse choice.
**Steps:** context, options considered, decision, consequences, revisit
condition. Keep under a page.
**Leaves behind:** `docs/decisions/NNNN-<slug>.md`, linked from the plan.

## /verify — build the checks for new machinery

**Trigger:** a new operator, solver, or transformation lands.
**Steps:** manufactured-solution or analytic-case test at design accuracy
order; conservation/invariant budget over a long run, asserted at machine
precision; positivity/structural guards; a *control* that must fail (e.g.
white noise where correlated noise is claimed) so the test has teeth.
**Leaves behind:** `tests/test_<module>.py` + an entry in the README status
table, same commit.

## /result — compute a result properly

**Trigger:** the plan calls for result R-n.
**Steps:** write `paper/figures/compute_<name>.py` emitting a JSON manifest of
*every* quantity to be quoted; run heavy parts in the background; add property
tests on the machinery (not on the specific numbers); apply the three-lies
check — boundary contamination, resolution dependence, below-floor quantities;
compute the floor if one is relevant.
**Leaves behind:** manifest in `paper/figures/out/`, tests, and a short plain-
language summary of what the result means and how far it can be trusted.

## /plate — make a validated figure

**Trigger:** a manifest exists and the article plan names a figure.
**Steps:** `paper/figures/make_<name>.py`, importing the shared stylesheet;
every panel gets its stamp — green "✓ <named check>" for validated content,
red "≈ <stated limit>" for qualitative content; labels derived from the
manifest, never typed; render, look at the image with fresh eyes, fix
collisions/overflow, re-render.
**Leaves behind:** the script plus PNG+PDF in `figures/out/` (gitignored,
regenerable), referenced from `ARTICLE_PLAN.md`.

## /floor — establish what the model cannot know

**Trigger:** before any recovery/identifiability/sensitivity claim.
**Steps:** rerun the identical forward computation at refined resolution (and
across seeds where stochastic); the floor is the difference, in the same units
as the claims; every claimed quantity is compared against it; below-floor
directions are excluded *by rule* and listed as such in the paper.
**Leaves behind:** the floor value in a manifest; the exclusion list in the
article plan.

## /negative-result — turn a failure into a section

**Trigger:** repeated failed attempts at a measurement (≥3 with different
configurations), or a claim that died under checking.
**Steps:** tabulate every attempt — configuration, outcome, why invalid; find
the common mechanism; state what the model must contain before the question
becomes askable; propose it to the human as a headline finding.
**Leaves behind:** the attempt table in the article; a commit whose message
records the verdict ("Record R-n as not measurable, and why").

## /numbers — enforce computed-numbers-only

**Trigger:** before any manuscript work, and in every claims audit.
**Steps:** `make_numbers.py` reads all manifests and emits macros
(`\newcommand`); grep the manuscript for digits not coming from macros; any
hand-typed number found is replaced by extending the manifest, not by
correcting the digit in place.
**Leaves behind:** `figures/out/numbers.tex`; a clean grep.

## /article — draft or extend the manuscript

**Trigger:** enough results exist to carry the thesis.
**Steps:** `ARTICLE_PLAN.md` first — every claim mapped to its figure and its
check; abstract states the model's biggest limitation in its first three
sentences, not in §Limitations; sections follow the plan; all numbers via
macros; every remaining gap is an explicit orange `\todo`, never silent.
**Leaves behind:** `paper/article.tex` compiling cleanly, with a build
recipe in its header comment.

## /claims-audit — the gate before "submittable"

**Trigger:** a draft exists; run before any external showing.
**Steps:** regenerate everything from a clean state; diff quoted numbers
against manifests; tag every claim exact / verified / qualitative / negative
and check no qualitative claim smuggles a number; verify each figure's stamp
still names a passing test; hunt over-claims with the project's own withdrawn-
claim episode as the standard of what confident-but-wrong looks like.
**Leaves behind:** an audit note (what was checked, what was fixed), and
fixes committed separately from new work.

## /status-report — the technical report

**Trigger:** end of a phase, or the human asks "where are we".
**Steps:** update the README status table; write or extend the report:
equations as implemented, ATs met with their evidence, open defects with
their diagnosis and the WP that fixes them, and what is blocked on the human.
**Leaves behind:** `paper/report.tex` (or `STATUS.md` for lighter projects).

## /outreach — plain-language artefacts

**Trigger:** a talk, demo, or non-specialist audience.
**Steps:** translate every term of art into everyday words (the test: a
colleague from another department understands each slide title alone); lead
with the human story — the hunches, the timeline from the commit log, the
actual steering messages; reuse the validated plates as the only visuals;
keep the stamps visible so honesty travels with the pictures.
**Leaves behind:** the deck/page plus its generator script, so it can be
regenerated when the numbers move.

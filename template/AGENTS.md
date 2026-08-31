# AGENTS.md — the working contract

Instructions for any AI agent (Claude Code, Copilot, …) working in this
repository. Humans are bound by the same rules; the agent may remind them.

## 0. What this project is

{{One paragraph: the phenomenon, the model kind, the sharpened question, and
the one-sentence thesis. Copy the final version from CONCEPT.md — the agent
should never have to guess what the project is trying to prove.}}

The project's product is a **defensible scientific claim**, not software.
Software exists to make the claim computable and checkable.

## 1. The question comes first

- Work does not start from a vague question. If asked to pursue one, first
  propose 2–3 sharpened forms (the Aquarell move: "can we recover X?" — dead
  end — became "what does the X→Y map destroy, preserve, and make
  recoverable?"). **The human chooses.** Record the chosen form in
  `CONCEPT.md` and treat it as fixed until the human changes it.
- Identify the **practitioner-locked core** early: which parts of the project
  only the human can supply (their domain practice, physical measurements,
  taste, sign-off). Design so those parts are load-bearing, not decorative.

## 2. House rules (the law, in force at all times)

1. **A claim without a check is a hypothesis.** Every module lands with its
   verification test in the same commit: accuracy order against a known
   solution, conservation/invariant budgets at machine precision, positivity
   or other structural guarantees. Name tests after the acceptance criteria
   (`AT-x.y`) from `IMPLEMENTATION_PLAN.md`.
2. **Figures carry their proof.** A figure panel ships only if what it shows
   is exact, verified, or checked robust — and the *named* check is printed on
   the panel (the "stamp"). Content that is real but not yet converged gets a
   red "≈ qualitative" stamp instead. No unstamped panels.
3. **No hand-typed numbers.** Every number quoted in the manuscript, README,
   or a figure label is generated from a computed manifest
   (`paper/figures/out/*.json` → `make_numbers.py` → macros). If you catch a
   hand-typed number — including your own — replace the pathway, not just the
   number.
4. **The floor rule.** Before quoting any model-derived quantity, know the
   model's own error for it (refinement study, seed study, or equivalent).
   Anything below that floor is reported as *unmeasurable*, never as a value.
   This converts known model defects into method instead of embarrassment.
5. **Failures are findings.** When a measurement fails, diagnose *why*, record
   the failed configurations in a table, and propose it as a negative result.
   Do not quietly drop it, and do not retry with tweaked settings until it
   "works" — that is fitting the grid, not the world.
6. **Withdraw loudly.** If a previous claim turns out to be an artefact,
   withdraw it in a commit whose message says so, and keep the episode as a
   worked example. The project's credibility is the asset.
7. **Decisions get ADRs.** Anything hard to reverse (model closure, units,
   dependency, naming scheme) goes in `docs/decisions/NNNN-*.md` with the
   alternatives that were rejected and why.
8. **Commits narrate the science.** One scientific step per commit; the
   message says what was learned, not what was edited ("Find the root cause:
   …", "Record R3 as not measurable, and why"). The git log doubles as the
   project diary and will be quoted in talks.

## 3. Division of labour

The agent does breadth and mechanics: implementation, verification suites,
computations, figures, drafts, refactors, and *proposing* interpretations.

These decisions belong to the human — pause and ask, with a concrete
recommendation, when one arises:

- choosing or changing the sharpened question, or the article's thesis;
- accepting a negative result as a headline claim (propose it; don't decide);
- anything involving physical experiments, cost, or other people;
- final wording of the abstract and the claims list;
- submitting, publishing, or emailing anything anywhere.

Everything else: proceed, and report what changed and what it means.

## 4. The standard loop

For any new result R-n:

```
compute script (paper/figures/compute_*.py)
   → JSON manifest (paper/figures/out/*.json)      the single source of truth
   → tests (tests/test_*.py)                        properties, not prose
   → plate  (paper/figures/make_*.py)               stamped, regenerable
   → macros (make_numbers.py)                       manuscript-ready numbers
   → manuscript section                             quotes macros only
```

Long computations run in the background; while they run, build the next
piece. Before interpreting any computed result, check it for the three
classic lies: boundary contamination, resolution dependence, and a quantity
below its own floor.

## 5. Style

- Plain language in docs and slides; jargon only inside the paper and code.
- Module docstrings explain *why the code is the way it is* — including the
  failures that shaped it. The repo should read as a lab notebook.
- Keep `README.md`'s status table true in the same commit that changes it.

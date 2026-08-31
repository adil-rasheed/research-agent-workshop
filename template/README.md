# {{PROJECT_NAME}}

> One-sentence claim: a {{MODEL_KIND — e.g. "physics-based, differentiable"}}
> model of {{PHENOMENON}}, built to answer: **{{SHARPENED_QUESTION}}**.

*This repository is stamped from a research-project template distilled from the
Aquarell project (a digital twin of the watercolour process: vague idea →
verified solver → article draft in three days of human–AI collaboration). The
template encodes the working method, not the subject. Replace every
`{{placeholder}}`, delete this paragraph, and keep the rules.*

## The two questions this repo must always be able to answer

1. **What is claimed?** — read `paper/` (the article and its plan).
2. **Why should anyone believe it?** — run `pytest`; every figure names the
   test that backs it, and every number in the paper is generated from a
   computed manifest.

If either answer degrades, fixing it outranks new features.

## Layout

```
README.md                    you are here — status table lives below
AGENTS.md                    the working contract for AI agents (and humans)
SKILLS.md                    named, repeatable procedures the agent runs
CONCEPT.md                   the idea, with its practitioner-locked core
IMPLEMENTATION_PLAN.md       phased work packages (WP) + acceptance tests (AT)
docs/decisions/              ADRs — every irreversible choice, numbered
docs/protocols/              conventions (units, frames, naming)
{{package}}/                 the model: core physics, calibration, metrics
tests/                       one test file per module; the ATs live here
paper/
  ARTICLE_PLAN.md            what the article claims and which figure proves it
  article.tex                the manuscript — numbers only via macros
  figures/make_*.py          one script per figure ("plate"), regenerable
  figures/compute_*.py       heavy results → JSON manifests in figures/out/
  figures/make_numbers.py    manifests → LaTeX macros (no hand-typed numbers)
```

## Quickstart

```bash
uv run --extra dev pytest -q                 # everything the project believes
uv run python -m {{package}}.verification    # accuracy-order table
uv run --extra figures python -m paper.figures.make_all   # regenerate plates
```

## Status

| Work package | Acceptance test | State |
|---|---|---|
| {{WP-1 short name}} | AT-1.1 {{what it verifies}} | not started |
| … | … | … |

Acceptance tests met so far: *(update this line in the same commit that turns
a test green — the README is part of the claim.)*

## The method, in five lines

1. **Sharpen before building.** The vague question goes in `CONCEPT.md`; work
   starts only when it has an answerable form (see `AGENTS.md` §1).
2. **Verify before trusting.** New machinery gets its accuracy/conservation
   test in the same commit that introduces it.
3. **Figures carry their proof.** A panel ships only with the named check
   printed on it; unconverged content is stamped as qualitative, in red.
4. **Numbers are computed, never typed.** Results → JSON manifest → macros →
   manuscript. A recompute rewrites the paper.
5. **Failures are results.** A measurement that cannot be made, honestly
   diagnosed, is often the strongest section in the article.

## Provenance

Method distilled from `Aquarell` (21 commits, 428 tests, 7 plates, 16-page
draft, 2 negative results kept on purpose). The parts of that project that
made it work are the rules above — not the speed.

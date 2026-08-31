# Research-agent workshop — founding a research project with AI

Everything needed to run the hands-on workshop: participants take one vague
idea from their own field through sharpen → literature scan → plan → one
computed result → one figure that carries its own proof, working in pairs
with an AI coding agent.

## What is in this folder

| File / folder | Who it is for | What it is |
|---|---|---|
| `WORKSHOP.md` | facilitator | The runbook: formats (90 min / half day / full day), timed agenda, checkpoints, failure modes, follow-up |
| `HANDOUT.md` | attendees | Step-by-step guide with copy-paste prompts and a ✅ done-when line per step — print one per pair |
| `template/` | attendees | The starter kit each pair copies as their project: `README.md`, `AGENTS.md` (the working contract), `SKILLS.md` (the named procedures) |

The other files the guides mention (`CONCEPT.md`, `literature/`,
`IMPLEMENTATION_PLAN.md`, `docs/decisions/`, …) do **not** ship here — they
are created by the skills as each pair works. That is the point.

## Facilitator quick checklist

**One week before**
- [ ] Send attendees the two prerequisites from `WORKSHOP.md` §3: a working,
      logged-in Claude Code with web search verified, and one vague research
      question written down. No idea, no seat.
- [ ] Decide format (taster / sprint / founding day) and book the room for
      pairs.

**Day before**
- [ ] Print `HANDOUT.md`, one per pair.
- [ ] Distribute this folder (zip, git host, or USB) so every pair can
      `cp -r template/ my-project`.
- [ ] Have the case-study slide deck ready as the opening, and a finished
      reference repo to show at checkpoints.
- [ ] One spare laptop, prepared and logged in, for install casualties.

**On the day**
- [ ] Run `WORKSHOP.md` §4. Keep the timeboxes; the deliverable is the arc,
      not polished software.
- [ ] Collect every pair's repo (or `CONCEPT.md` + gap statement + plate) at
      the end.

**Two weeks after**
- [ ] Ask which WP-1s actually ran. That number — not the day's mood — is
      the workshop's result.

## Distributing to attendees

```bash
cd "$(dirname "$0")" 2>/dev/null || cd .
zip -r research-agent-workshop.zip . -x "*.zip"
```

Attendees need the whole folder: the handout tells them to copy `template/`
as their project and to read `AGENTS.md`/`SKILLS.md` from inside it.

## Provenance

Method distilled from the Aquarell case study (vague idea → verified solver
→ article draft in three days of human–AI collaboration; 21 commits, 428
tests, 7 validated figures, 2 negative results kept on purpose). The
workshop teaches the rules that made that work trustworthy — the speed comes
free.

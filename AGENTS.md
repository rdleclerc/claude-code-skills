# AGENTS.md

Agent-facing rules for `agentic-uber-skills`.

## What is here

- `uberrca/`: the root-cause skill. Coding sessions use it through symlinks in
  `~/.claude/skills` and `~/.codex/skills`.
- `uberassess/`: kept only because the Gaia repo's
  `skills/gaia-code-output-evaluation` reads `uberassess/SKILL.md` by path. Do
  not install it, extend it, or route to it. Remove it once that Gaia skill no
  longer names it.
- `evals/failures/` and `scripts/validate_failure_case.py`: the process-layer
  failure cases, the case grammar, and the validator. The Gaia repo's
  `evals/failures/README.md` and `tests/integration/failure_evals.test.mjs`
  depend on these paths.
- `coordination/`, `learning/`, `reports/`, `reviews/`: records. The Gaia
  overseer report reads `coordination/process-rearchitecture-202607/` and
  `learning/inbox/`.

## Edit rules

- Keep `uberrca` short. Add a line only for something the model cannot already
  know: a house standard, a format, or a reason. Test a change with one run
  with the skill and one run without it.
- Do not add a skill, validator, or process layer until repeated real use
  shows the need.
- Failure cases pushed here stay sanitized: no names, credentials, message
  contents, or machine-specific paths. See `evals/failures/README.md`.
- Do not commit, tag, push, or publish without explicit user authorization.

## Checks

```bash
python3 -m unittest discover -s tests -v
python3 scripts/validate_failure_case.py evals/failures/cases/
```

After changing `uberrca`, confirm that the installed links still resolve:

```bash
ls -l ~/.claude/skills/uberrca ~/.codex/skills/uberrca
```

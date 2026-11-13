# agentic-uber-skills

Two portable `SKILL.md` skills and a shared failure-case registry.

| Path | What it is |
|---|---|
| [uberrca](uberrca/) | Root-cause analysis for incidents and repeat failures. |
| [uberassess](uberassess/) | Source-to-recommendation assessment. Kept only because the Gaia repo's code-output evaluation workflow reads it by path. It is no longer installed for coding sessions, and it goes when that workflow stops naming it. |
| [evals/failures](evals/failures/) | The process-layer failure cases, and the case grammar that the Gaia repo's failure registry points at. |
| `scripts/validate_failure_case.py` | Validates failure cases here and in the Gaia repo. |

## What was removed

On 2026-11-13 the plan-and-review lifecycle and its utilities were removed:
`ubergoal`, `uberplan`, `uberaccept`, `uberarchitect`, `ubersimplify`,
`uberskillevolver`, `uber-skill-creator`, `testing-strategy`, and `ubershow`,
with their lint, evals, and shared references. Most had not been used since
July 2026, and current models do the same work from a short rules file.
`uberrca` went from about 1,500 words to about 400. Commit `d685d68` is the
last one with the full pack.

`coordination/`, `learning/`, `reports/`, and `reviews/` are records from that
period. The Gaia overseer report still reads
`coordination/process-rearchitecture-202607/` and `learning/inbox/`.

## Install

```bash
git clone https://github.com/rdleclerc/agentic-uber-skills.git
cd agentic-uber-skills
for d in ~/.claude/skills ~/.codex/skills; do mkdir -p "$d"; ln -sfn "$PWD/uberrca" "$d/uberrca"; done
```

With symlinks, `git pull --ff-only` updates the installed skill.

## Checks

```bash
python3 -m unittest discover -s tests -v
python3 scripts/validate_failure_case.py evals/failures/cases/
```

## License

MIT

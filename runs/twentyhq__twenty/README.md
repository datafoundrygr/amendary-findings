# Docs check of twentyhq/twenty

Run on 2026-11-29T05:57:59+00:00 by Amendary. Nothing in this folder was edited by hand.

## What was checked

- Repo: https://github.com/twentyhq/twenty
- Window: commit, 1cd3d7edab43a4a9d39e13c02dcac37037667356 to 5377e23e7c66c2c3512e9b2f2d4b40f62a025d49
- Docs read at commit abf590a5544a14582c87c6e6b4d97a90aab36e64 (default branch head at run start), folder `packages/twenty-docs/user-guide`
- Docs pages read: 130
- Changes checked: 1, of which 0 reached the drafter
- Models: claude-haiku-5-5, claude-sonnet-5-5
- Cost: $2.66

## What was found

No sentence passed the keep rule.

## What was held and why

Nothing was held.

## Every drafted item

Each item the drafter produced is in `record.json` with its outcome:

- kept: 0
- held: 0
- dropped_by_keep_rule: 0
- drafter_found_nothing: 0
- error: 0

The console log of the run is kept privately and is not part of this record.

Only items that pass the keep rule go to `findings.json`. The keep rule keeps a correction that
production would publish without review (no hold, content review passed) and that changes a value
a diff hunk changed.

## Rerun

```
uv run python scripts/public_findings.py --repo twentyhq/twenty --docs-ref abf590a5544a14582c87c6e6b4d97a90aab36e64 --yes --commit 5377e23e7c66c2c3512e9b2f2d4b40f62a025d49
```

Amendary code: commit 9acfaaac97c31a5f23d26610f30bd504024b720b, with uncommitted changes
Prompt versions: PROMPT_VERSION 2026-11-29.1, FULL_EVIDENCE_VERSION 2026-10-11.1

Models can answer differently on a rerun, so a rerun may not match this record exactly.

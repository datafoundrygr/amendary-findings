# Docs check of formbricks/formbricks

Run on 2026-11-29T05:53:16+00:00 by Amendary. Nothing in this folder was edited by hand.

## What was checked

- Repo: https://github.com/formbricks/formbricks
- Window: commit, 5f1768696455f9b34c655bebbad552a1cdcc53c7 to 871e1a4dd00a14fd4ae6c244141b079de9279cdf
- Docs read at commit 8244052b68fa995a38c4d41d20ee99d0f2e55522 (default branch head at run start), folder `docs/platform`
- Docs pages read: 30
- Changes checked: 1, of which 1 reached the drafter
- Models: claude-haiku-5-5, claude-sonnet-5-5
- Cost: $0.84

## What was found

No sentence passed the keep rule.

## What was held and why

- `docs/platform/mcp/overview.mdx`, commit 871e1a4: region finding held: ['drops_value', 'removes_content']

## Every drafted item

Each item the drafter produced is in `record.json` with its outcome:

- kept: 0
- held: 1
- dropped_by_keep_rule: 0
- drafter_found_nothing: 0
- error: 0

The console log of the run is kept privately and is not part of this record.

Only items that pass the keep rule go to `findings.json`. The keep rule keeps a correction that
production would publish without review (no hold, content review passed) and that changes a value
a diff hunk changed.

## Rerun

```
uv run python scripts/public_findings.py --repo formbricks/formbricks --docs-ref 8244052b68fa995a38c4d41d20ee99d0f2e55522 --yes --commit 871e1a4dd00a14fd4ae6c244141b079de9279cdf
```

Amendary code: commit 9acfaaac97c31a5f23d26610f30bd504024b720b, with uncommitted changes
Prompt versions: PROMPT_VERSION 2026-11-29.1, FULL_EVIDENCE_VERSION 2026-10-11.1

Models can answer differently on a rerun, so a rerun may not match this record exactly.

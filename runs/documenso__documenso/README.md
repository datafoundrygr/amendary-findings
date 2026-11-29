# Docs check of documenso/documenso

Run on 2026-11-29T06:23:08+00:00 by Amendary. Nothing in this folder was edited by hand.

## What was checked

- Repo: https://github.com/documenso/documenso
- Window: commit, 39ae85483ae0941b7b273bc0270d9687ff42f8fb to a1d4bec1430a937395db9a4aae28979cd71c2831
- Docs read at commit 3cfdf7f7648117846d7a78b9b37be19641ba8e0d (default branch head at run start), folder `apps/docs/content/docs/users`
- Docs pages read: 42
- Changes checked: 1, of which 1 reached the drafter
- Models: claude-haiku-5-5, claude-sonnet-5-5
- Cost: $0.81

## What was found

No sentence passed the keep rule.

## What was held and why

- `apps/docs/content/docs/users/documents/upload.mdx`, commit a1d4bec: region finding held: ['removes_content', 'addition']
- `apps/docs/content/docs/users/documents/upload.mdx`, commit a1d4bec: region finding held: ['plan_failed']

## Every drafted item

Each item the drafter produced is in `record.json` with its outcome:

- kept: 0
- held: 2
- dropped_by_keep_rule: 0
- drafter_found_nothing: 0
- error: 0

The console log of the run is kept privately and is not part of this record.

Only items that pass the keep rule go to `findings.json`. The keep rule keeps a correction that
production would publish without review (no hold, content review passed) and that changes a value
a diff hunk changed.

## Rerun

```
uv run python scripts/public_findings.py --repo documenso/documenso --docs-ref 3cfdf7f7648117846d7a78b9b37be19641ba8e0d --yes --commit a1d4bec1430a937395db9a4aae28979cd71c2831
```

Amendary code: commit 9acfaaac97c31a5f23d26610f30bd504024b720b, with uncommitted changes
Prompt versions: PROMPT_VERSION 2026-11-29.1, FULL_EVIDENCE_VERSION 2026-10-11.1

Models can answer differently on a rerun, so a rerun may not match this record exactly.

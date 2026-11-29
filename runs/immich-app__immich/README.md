# Docs check of immich-app/immich

Run on 2026-11-29T06:13:47+00:00 by Amendary. Nothing in this folder was edited by hand.

## What was checked

- Repo: https://github.com/immich-app/immich
- Window: commit, 051d87df49d323463d32170c1e9443c46f33c3ce to 5372d5ef19eb3ee3eddf8002ba404e99cdfe330e
- Docs read at commit 2998cfc4a802831abd3d8a2ccb422a570184f672 (default branch head at run start), folder `docs/docs`
- Docs pages read: 87
- Changes checked: 1, of which 0 reached the drafter
- Models: claude-haiku-5-5, claude-sonnet-5-5
- Cost: $1.43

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
uv run python scripts/public_findings.py --repo immich-app/immich --docs-ref 2998cfc4a802831abd3d8a2ccb422a570184f672 --yes --commit 5372d5ef19eb3ee3eddf8002ba404e99cdfe330e
```

Amendary code: commit 9acfaaac97c31a5f23d26610f30bd504024b720b, with uncommitted changes
Prompt versions: PROMPT_VERSION 2026-11-29.1, FULL_EVIDENCE_VERSION 2026-10-11.1

Models can answer differently on a rerun, so a rerun may not match this record exactly.

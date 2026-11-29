# Docs check of sissbruecker/linkding

Run on 2026-11-29T06:27:58+00:00 by Amendary. Nothing in this folder was edited by hand.

## What was checked

- Repo: https://github.com/sissbruecker/linkding
- Window: commit, 22a1fc80ad2610b44a804418ed8e405673161c08 to 25470edb2c7e1acee84ba9c6eaaf5117c5c7f6a7
- Docs read at commit 27b7303baf41bb28babc610ac8eaa486e1ddfab5 (default branch head at run start), folder `docs/src/content/docs`
- Docs pages read: 15
- Changes checked: 1, of which 1 reached the drafter
- Models: claude-haiku-5-5, claude-sonnet-5-5
- Cost: $0.37

## What was found

### `docs/src/content/docs/options.md`

- Says: Defaults to 60 seconds; on lower-powered hardware you may need to increase this value.
- Should say: Defaults to 120 seconds; on lower-powered hardware you may need to increase this value.
- Value: 60 changed to 120
- Commit: 25470ed Remove ads and cookie banners from HTML snapshots (#695)

## What was held and why

- `docs/src/content/docs/archiving.md`, commit 25470ed: region finding held: ['unverified_value', 'drops_value']

## Every drafted item

Each item the drafter produced is in `record.json` with its outcome:

- kept: 1
- held: 1
- dropped_by_keep_rule: 1
- drafter_found_nothing: 1
- error: 0

The console log of the run is kept privately and is not part of this record.

Only items that pass the keep rule go to `findings.json`. The keep rule keeps a correction that
production would publish without review (no hold, content review passed) and that changes a value
a diff hunk changed.

## Rerun

```
uv run python scripts/public_findings.py --repo sissbruecker/linkding --docs-ref 27b7303baf41bb28babc610ac8eaa486e1ddfab5 --yes --commit 25470edb2c7e1acee84ba9c6eaaf5117c5c7f6a7
```

Amendary code: commit 9acfaaac97c31a5f23d26610f30bd504024b720b, with uncommitted changes
Prompt versions: PROMPT_VERSION 2026-11-29.1, FULL_EVIDENCE_VERSION 2026-10-11.1

Models can answer differently on a rerun, so a rerun may not match this record exactly.

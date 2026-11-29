# Docs check of paperless-ngx/paperless-ngx

Run on 2026-11-29T05:49:01+00:00 by Amendary. Nothing in this folder was edited by hand.

## What was checked

- Repo: https://github.com/paperless-ngx/paperless-ngx
- Window: commit, 19fdc3b815cdcaf0ad869557c45c27ef7d2215b3 to 53d9aa34a1dac2a85f3f7b1f1aef4acc63a93508
- Docs read at commit 0cb56c49bbcabe0a49c168dbe2859aaec014e7e4 (default branch head at run start), folder `docs`
- Docs pages read: 12
- Changes checked: 1, of which 1 reached the drafter
- Models: claude-haiku-5-5, claude-sonnet-5-5
- Cost: $1.58

## What was found

No sentence passed the keep rule.

## What was held and why

Nothing was held.

## Every drafted item

Each item the drafter produced is in `record.json` with its outcome:

- kept: 0
- held: 0
- dropped_by_keep_rule: 0
- drafter_found_nothing: 1
- error: 0

The console log of the run is kept privately and is not part of this record.

Only items that pass the keep rule go to `findings.json`. The keep rule keeps a correction that
production would publish without review (no hold, content review passed) and that changes a value
a diff hunk changed.

## Rerun

```
uv run python scripts/public_findings.py --repo paperless-ngx/paperless-ngx --docs-ref 0cb56c49bbcabe0a49c168dbe2859aaec014e7e4 --yes --commit 53d9aa34a1dac2a85f3f7b1f1aef4acc63a93508
```

Amendary code: commit 9acfaaac97c31a5f23d26610f30bd504024b720b, with uncommitted changes
Prompt versions: PROMPT_VERSION 2026-11-29.1, FULL_EVIDENCE_VERSION 2026-10-11.1

Models can answer differently on a rerun, so a rerun may not match this record exactly.

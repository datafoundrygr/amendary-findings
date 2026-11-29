# Amendary public findings

Raw output from [Amendary](https://amendary.com) runs on public open source projects. Amendary watches code changes and drafts fixes for docs and help articles that a change made wrong.

Each run checked one landed commit against the project's docs as they were on the default branch at run time. Every run is here, including the ones that found nothing or missed something. Nothing in `runs/` was edited by hand.

## Results (29 November 2026)

| Project | Commit | What changed | Result |
| --- | --- | --- | --- |
| [documenso/documenso](https://github.com/documenso/documenso) | [a1d4bec](https://github.com/documenso/documenso/commit/a1d4bec1430a937395db9a4aae28979cd71c2831) | Encrypted PDFs that open without a password are now accepted | Found. Drafted a fix to the upload page, held for review |
| [formbricks/formbricks](https://github.com/formbricks/formbricks) | [871e1a4](https://github.com/formbricks/formbricks/commit/871e1a4dd00a14fd4ae6c244141b079de9279cdf) | The "Authorized Apps" menu was renamed "MCP" | Found. Drafted "Settings → Account → MCP", held for review |
| [sissbruecker/linkding](https://github.com/sissbruecker/linkding) | [25470ed](https://github.com/sissbruecker/linkding/commit/25470edb2c7e1acee84ba9c6eaaf5117c5c7f6a7) | A timeout default changed from 60 to 120 seconds | Found. A community PR ([#1521](https://github.com/sissbruecker/linkding/pull/1521)) proposed the same fix first |
| [binwiederhier/ntfy](https://github.com/binwiederhier/ntfy) | [eed233a](https://github.com/binwiederhier/ntfy/commit/eed233a793baa67925744256d06481f84e8ea122) | A rate limit changed from 10 to 5 seconds | Drafted the FAQ fix; our script's value filter dropped it |
| [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | [53d9aa3](https://github.com/paperless-ngx/paperless-ngx/commit/53d9aa34a1dac2a85f3f7b1f1aef4acc63a93508) | Reading the app configuration now needs the view permission | Missed. Checked the wrong page |
| [twentyhq/twenty](https://github.com/twentyhq/twenty) | [5377e23](https://github.com/twentyhq/twenty/commit/5377e23e7c66c2c3512e9b2f2d4b40f62a025d49) | The Settings → Accounts menu was removed | Missed |
| [immich-app/immich](https://github.com/immich-app/immich) | [5372d5e](https://github.com/immich-app/immich/commit/5372d5ef19eb3ee3eddf8002ba404e99cdfe330e) | Onboarding now preselects the storage template | Missed |

"Held for review" means Amendary would not publish the fix on its own: a person approves it first. That is how the product treats changes that add or remove content.

## How these were chosen

We picked these commits by hand because each one left a docs page wrong, then ran Amendary on each of them. Five come from the last 90 days of popular projects. Two are older test cases: linkding (April 2024) and ntfy (February 2022). So this is a set of known problems, not a random sample, and it says nothing about how often Amendary finds drift it was not pointed at.

## What is in each run folder

- `record.json`: everything the run did. The exact command, the commit and docs revision checked, model and prompt versions, spend, every page drafted and its outcome (kept, held with reasons, dropped with reasons, found nothing, error).
- `findings.json`: the fixes our script would publish without review (simple value replacements only).
- `README.md`: a short summary of the run.

The runner is part of Amendary's code and is not public. The records are written by the runner itself; secrets are never written.

## Licenses

Quoted docs text belongs to each project and stays under its license. Check the linked repository for terms.

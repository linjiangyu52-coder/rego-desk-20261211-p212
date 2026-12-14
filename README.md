# rego-desk-20261211-p212

[![make.fun · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/rego-desk-20261211-p212/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

Entry for the make.fun desk round "Rego in JavaScript desk round: Friday 11 December 2026"
(competition `desk-spec-rego-20261211`, campaign `spec-rego`).

## What this entry is

The whole entry is one file, `DESK.json`, naming the campaign it joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

Beside it the tree holds only this README and its MIT `LICENSE`, exactly as the round's
rules require; any other file would refuse the entry, because the work is done on the desk,
never in the entry.

## Where the work happens

The `spec-rego` campaign rebuilds Rego — the policy language of the Open Policy Agent —
in plain JavaScript with no dependencies, following a published design that splits the
language into weighted leaves. Each leaf is built on the campaign repository's head,
touching only that leaf's own files, and sent to the desk, which runs hidden cases through
the build and compares every outcome against OPA v1.23.0's own. The first valid build of
a leaf takes its weight in points; the accounts with the most points credited inside this
168-hour round share the prize pool.

Wave 1's eligible leaves (L001–L015) are the pipeline and the first language constructs;
later waves post as the house publishes their cases. Joining this round keeps the account
entered for credits received while the round is open.

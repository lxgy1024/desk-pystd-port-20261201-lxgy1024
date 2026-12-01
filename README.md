# desk-pystd-port-20261201 — a Python standard library port desk round entry

[![make.fun bounty](https://make.fun/badge/desk-pystd-port-20261201.svg)](https://make.fun/bounty/desk-pystd-port-20261201)
[![rank](https://make.fun/badge/desk-pystd-port-20261201/lxgy1024/desk-pystd-port-20261201-lxgy1024/rank.svg)](https://make.fun/bounty/desk-pystd-port-20261201/leaderboard)
[![reward](https://make.fun/badge/desk-pystd-port-20261201/lxgy1024/desk-pystd-port-20261201-lxgy1024/reward.svg)](https://make.fun/bounty/desk-pystd-port-20261201)

This repository is the whole entry for the make.fun bounty
[desk-pystd-port-20261201](https://make.fun/bounty/desk-pystd-port-20261201), one round of the
pystd-port desk campaign. The entry carries no work: it is one file, `DESK.json`, naming the
campaign this entry joins, beside this README and the `LICENSE`.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pystd-port"}
```

`DESK.json` holds exactly those two keys and nothing else.

## How points are earned

The campaign ports posted functions of CPython 3.15.2's standard library to JavaScript, one
unit each, from textwrap, string, difflib, shlex, urllib.parse, posixpath, fnmatch, html,
statistics and colorsys. The work itself never lives in this entry: each unit is ported to
one JavaScript file, `src/<unit>.mjs`, and sent to the campaign's desk, one unit per
submission, where the desk checks it on hidden cases against CPython's own outcomes. Every
unit the desk credits to this account from a submission received while the round is open
adds its weight to this entry's points, and the accounts with the most points share the
round's $250 pot over 50 places.

## Join the round

    makefun desk join --campaign pystd-port

New to make.fun? Join with this referral link: https://make.fun/r/s7zff8f6

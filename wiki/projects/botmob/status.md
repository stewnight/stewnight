# BOTMOB status tracker

**Checked:** Sat 19 Dec 2026, 6:22pm NZDT, live GitHub state of `stewnight/botmob` (issues, PRs, checks, workflow runs, branches), read from the Grok Bot box.
**Assumed:** Nothing here claims a deploy or a player test. "Merged" means on `main`; it does not mean live on botmob.gg or botmob.biglilweb.com.
**Source of truth for delivery:** the GitHub tracker [stewnight/botmob #66](https://github.com/stewnight/botmob/issues/66) (Player Platform). This page mirrors it for the wiki and does not replace it.

`main` head: `56cbf4f` (PR #101, merged 19 Dec 2026 4:33pm NZDT). Main CI on `56cbf4f` passed (run 50438297186, finished 4:40pm NZDT).

## Summary

- Four PRs merged on 19 Dec: #106, #105, #103, #101.
- Two PRs open: #104 (#80 combat feedback, on hold for the #111 M4 flake) and #112 (test fix for #111).
- Parent issues #68, #69 and #79 are **still open on purpose**. The merged PRs closed only their slice issues (#108, #109, #110). See the drift check below.
- Player Platform phases #67, #68, #69, #70, #71, #72 are all open. Tracker #66 is open.

## Merged on 19 Dec 2026

| PR | Merged (NZDT) | Merge commit | Closes | Parent left open |
| --- | --- | --- | --- | --- |
| [#106](https://github.com/stewnight/botmob/pull/106) feat(platform): Nakama runtime, guest client and local compose | 2:52pm | `985c69f` | [#108](https://github.com/stewnight/botmob/issues/108) | [#68](https://github.com/stewnight/botmob/issues/68) open |
| [#105](https://github.com/stewnight/botmob/pull/105) feat(garage): co-op workbench with truthful bot costs | 3:05pm | `fac80ba` | [#110](https://github.com/stewnight/botmob/issues/110) | [#79](https://github.com/stewnight/botmob/issues/79) open |
| [#103](https://github.com/stewnight/botmob/pull/103) feat(playtest): offline disabled-by-default PIN-room registry | 3:05pm | `a8b71e9` | [#109](https://github.com/stewnight/botmob/issues/109) | [#69](https://github.com/stewnight/botmob/issues/69) open |
| [#101](https://github.com/stewnight/botmob/pull/101) feat(view): painted 2D cast, 3D chassis behind a flag | 4:33pm | `56cbf4f` | [#102](https://github.com/stewnight/botmob/issues/102) (closed 4:33pm) | none |

## Drift check (claims vs live state)

| Claim | Live state at 6:22pm NZDT | Verdict |
| --- | --- | --- |
| #68 done because PR #106 merged | PR #106 body says "Refs #68" and closes #108. #108 says "Code-only slice of #68 via #106. No live sign-in, DB or infrastructure activation." #68 is open. | #68 stays **open**. Only the local runtime slice (#108) landed. |
| #69 done because PR #103 merged | PR #103 closes **#109**, not #69. #109 says "Disabled standalone room core only via #103. Online room admission stays under #69." #69 is open and still depends on #67 and #68. | #69 stays **open**. #103 is linked to #109, not #69. |
| #79 done because PR #105 merged | PR #105 closes #110. #110 says "Keep #79 and #107 open for remaining player checks and solo parity." #79 is open. | #79 stays **open**. |
| #102 done, PR #101 merged (`56cbf4f`) | PR #101 says "Closes #102". #102 closed completed at 4:33pm NZDT. | Correct. |
| PR #104 (#80) open, held by #111 | #104 open at `0f96482`; headless check failed (run 50428990725). Games comment 3:20pm NZDT: independent source review PASS, HOLD because headless failed on #111; keep #80 open, browser and reduced-FX acceptance outstanding. Body says "Refs #80 (partial)". #80 open. | Correct. |
| #107 open | #107 "Garage: bring solo selection and cost previews to parity with co-op (#79)" is open, no PR yet. | Correct. |
| #67 web shell in progress via Grok Build | #67 is open with no comments. No open PR for #67. Branch `frontend/67-returning-home-1217` last commit 17 Dec 7:44pm NZDT. PR #82 (Returning Home, branded web loading; "Refs #66") merged 17 Dec 8:47pm NZDT. | #67 **open** is confirmed. "In progress via Grok Build" is **not verified** from GitHub. |

## Open work

| Item | State | Next step / blocker |
| --- | --- | --- |
| [#111](https://github.com/stewnight/botmob/issues/111) M4 reconnect flake | open | Fix in [#112](https://github.com/stewnight/botmob/pull/112) (`3ec7e20`, "Closes #111"), opened 6:18pm NZDT; headless CI in progress at check time. PR notes a rarer separate "live Fork Bomb" flake (about 1 in 20-60 runs), not fixed by #112. |
| [#104](https://github.com/stewnight/botmob/pull/104) co-op damage attribution feed and debrief (#80) | open, held | Needs #111 fixed, CI re-run green on its exact head, and browser plus reduced-FX acceptance. Partial for #80. |
| [#80](https://github.com/stewnight/botmob/issues/80) co-op combat feedback | open | Waits on #104 and acceptance checks. |
| [#79](https://github.com/stewnight/botmob/issues/79) co-op Garage 01 workbench | open | Co-op slice merged via #105/#110; remaining player checks outstanding. |
| [#107](https://github.com/stewnight/botmob/issues/107) solo Garage parity with co-op | open | Follow-up to #105; no PR yet. |
| [#67](https://github.com/stewnight/botmob/issues/67) P1 branded web loader and menu-to-debrief flow | open | No open PR on GitHub. |
| [#68](https://github.com/stewnight/botmob/issues/68) P2 Nakama + PostgreSQL | open | Local runtime slice merged (#106/#108). Stew approved self-hosted `botmob-nakama` + `botmob-postgres` on Coolify (comment on #68, 18 Dec 2:37pm NZDT). Live provisioning not verified here. |
| [#69](https://github.com/stewnight/botmob/issues/69) P3 multi-room allocator and invites | open | Offline PIN core merged (#103/#109). Depends on #67 and #68. |
| [#70](https://github.com/stewnight/botmob/issues/70), [#71](https://github.com/stewnight/botmob/issues/71), [#72](https://github.com/stewnight/botmob/issues/72) P4-P6 | open | Not started on GitHub (no PRs found). |

## Gates (from tracker #66, historical wording kept)

- Merge gate: fresh independent cross-family review plus green exact-head CI before any merge.
- Separate Stew approval: infrastructure provisioning, DNS (including any botmob.gg cutover), production migrations, keys, spend.

## Related wiki pages

- [AI software factory spec (BOTMOB first)](factory-spec.md)

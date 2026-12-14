Source: Wraith factory spec Page, approved by Stew 15 Dec 2026 12:10pm NZDT

# AI software factory spec (BOTMOB first)

A portable factory spec for every project: one command proves a player-visible outcome, and code you own blocks any merge that breaks it. BOTMOB is the worked example. v2, rebuilt with Hermes (Games, Default) and a Gemini 4 Neon T3 thread.

Page: https://cursor.com/canvas/store-73860f6e-9292-46a8-98f6-c2d1128d9dff/f3533e71-9867-4a5a-a236-6908e38dc801

Contents

1. The new point of view
2. Portable factory spec
3. BOTMOB worked example
4. Lanes across hosts and profiles
5. State, leases and proof
6. Skills and plugins to build
7. Where Hermes and Neon agreed and disagreed
8. Pitfalls
9. Getting started checklist
10. Tools to integrate
11. What is not verified
12. Sources

> **The one idea.** A factory is one command that proves a player-visible outcome, plus a gate that goes red when that proof breaks. Prove the gate catches a deliberately broken guard before adding more agents. Everything else is lanes, leases and proof files.

Labels: F = fact I checked. I = my inference. R = recommendation. Hermes and Neon views are attributed and quoted only from what they wrote. Checked 15 Dec 2026, 12:02pm NZDT.

## 1. The new point of view

Do this: stop thinking in approvals and rules. Think in contracts, gates and evidence that live in the repo.

| v1 said | v2 says |
| --- | --- |
| Fit agents around Stew's approval gates | Gates are code: a red required check is the only 'no'. Safety lives in the technique (no secrets in CI, separate review of tests) |
| Turn every correction into a lint rule | Encode repeated or costly mistakes at the cheapest reliable layer (Games and Default both said this) |
| Ban most comments | Ban narrative and excuse comments; keep short invariant and wire-format notes (all three agreed) |
| Review shrinks to artifacts | Artifacts for behaviour, plus a short diff review for boundaries, schema, auth and test changes (all three) |
| Track revert rate | Track time to a verified playable change, escaped defects and flaky failures (Games, Default) |
| Many threads in parallel | Two writers max at first. Parallelize verification, not writing (Default) |

F: poteto's post says the term is "semantically diffused" and the best factories are "the ones you build and design yourself with your own code". v2 keeps that core and drops the rest of v1's framing.

## 2. Portable factory spec

Do this: every repo gets the same five things, so any agent on any host can run the same proof locally and in CI.

| File | What it holds | Source |
| --- | --- | --- |
| factory.toml | The contract: player outcome, verify tiers, which paths need which checks, pinned tool versions | Games (Default proposed factory.yaml; R: pick one name, I suggest toml) |
| tools/verify fast \| pr \| nightly | One entry point. CI calls the same command agents run | Games; Default calls it tools/factory verify |
| tools/boundaries.py + boundaries.json | Which folders may depend on which; banned calls per layer; root-cause error messages | Default, Games; Neon calls it check_boundaries.py |
| tests/replay/ + tests/golden/ | Recorded inputs, seed, tick; expected outcome; first divergent tick on failure | All three |
| proof.json (CI artifact) | Commit, tool hashes, seed, cases run, traces, clip links | Games (proof.json), Default (run.json) |
| AGENTS.md (one page) | Commands, layer map, 'tools/verify is the truth', where cards and proof go | v1, R |
| Required check factory/verify | The one check that blocks merge to main | Default |

| Tier | Runs | Blocks merge? |
| --- | --- | --- |
| fast | Format, lint, boundaries, banned calls, unit-sized table tests. Seconds | Yes |
| pr | Cold headless import, headless cases, playtest smoke, golden replay twice, export boot | Yes |
| nightly | Four clients, jitter, seed sweep, Mac vs Linux replay differential, guard mutations | No; a failure opens a card |

R: for web projects (Enclave Chat, Trellis, sites) swap the Godot replay for Playwright and API fixtures, as Default suggested. The files and tiers stay the same.

## 3. BOTMOB worked example

Do this: BOTMOB already has most foundations. Close the gaps, write the first contract, and prove the gate bites.

F: repo is https://github.com/stewnight/botmob (renamed from bolt-herd; GitHub redirects the old name). Private, default branch main. Read via the GitHub API and the Neon thread on 15 Dec 2026, 12:02pm NZDT.

| Already there (F) | Evidence |
| --- | --- |
| Layers: sim, adapters, net, view, app | Top-level folders; docs/plan/03-tech-architecture.md |
| Pinned Godot 4.8, Blender 5.3.1, gdtoolkit | tools/versions.json, tools/check_versions.sh |
| CI: gdformat and gdlint, headless exit codes, playtest smoke, asset pipeline | .github/workflows/ci.yml (jobs headless, asset-pipeline) |
| Record and replay tapes | adapters/tape.gd, docs/tape-v1.md, sim/replay_log.gd, tests/headless/replay_cases.gd |
| Tagged releases with checksums | .github/workflows/release.yml, tools/package_release.sh |

| Gap (from Neon's audit, I spot-checked file names) | Fix |
| --- | --- |
| No AGENTS.md | Add the one-page file |
| Lint skips view/ and tools/*.gd | Extend the gdformat and gdlint paths |
| test_export_smoke.sh exists but is not in CI | Wire it into the pr tier |
| app/playtest/field.gd steps both PlaytestRoom and HerdWorld (Neon: 775-line file) | Split it before parallel writers |
| Two unmerged branches touch the same app files | Land feat/web-dedicated-server, then rebase feat/art-overhaul-v1 |
| Old bolt-herd names in export and release files | Rename in one small PR |

1. **Write the first contract.** Two players host and join, herd, score exactly once, retry, both see a clean round. Default framed it as the last bot; Games as finishing Windmill Row in two browsers (Windmill Row is on an unmerged branch, per Neon).
2. **Add tools/boundaries.py.** sim/ may not touch Node, SceneTree, Time, OS, Input, nav or physics servers, global random, view/, net/ or app/. Only adapters/ call nav and physics. view/ reads samples only. net/snapshot/ may not depend on net/playtest/. (Neon's list; Games and Default agree on the sim rule.)
3. **Add the golden replay.** tests/replay/<contract>.jsonl: version, map digest, seed, tick, player, sequence, inputs. Run twice, compare sorted integer authority state, report the first divergent tick, entity and field. No pixel or float-physics lockstep (Games).
4. **Fail on silent errors.** Engine script errors fail the run even when Godot exits 0; so do timeouts and missing cases (Games, Default).
5. **Run the break-a-guard pilot.** Disable the closed-gate check or the score-once rule on purpose. If CI stays green, fix the test before scaling writers (Games, Default).
6. **Make factory/verify required on main.** Then emit proof.json from every PR run.

```toml
# factory.toml (sketch, R)
[contract]
id = "coop-score-once"
says = "2 players host+join, herd, score exactly once, retry, clean round"
replay = "tests/replay/coop_score_once.jsonl"
golden = "tests/golden/coop_score_once.json"

[verify]
fast = ["format", "lint", "boundaries"]
pr = ["import", "headless_cases", "playtest_smoke", "replay_x2", "export_smoke"]
nightly = ["four_clients", "jitter", "seed_sweep", "mac_linux_diff", "guard_mutations"]

[review]
separate_owner = ["tests/golden/**", "tests/replay/**", "tools/boundaries.*", "factory.toml"]
```

## 4. Lanes across hosts and profiles

Do this: schedule by capability and free resources, keep the required multiplayer check on one isolated runner, use other hosts for diagnostics.

| Host | Load at check (F) | Games' lane | Default's lane |
| --- | --- | --- | --- |
| server8th | 36% CPU, 24.8 GB free | Orchestration, fast CI | Coordinates |
| server7 | 56% CPU, 13.9 GB free | Isolated Linux headless and browser CI | Isolated Linux headless checks |
| Mac Studio | 17% CPU, 31.9 GB free | Writers in fresh worktrees, Blender to GLB, Godot | Godot/Blender and captures |
| macmini | 5% CPU, 7.4 GB free | Clean macOS export and launch | Clean macOS exports |
| servera | 14% CPU, 4.1 GB free | Lightweight boundary checks | Static checks |
| serverz2 | 1% CPU, 3.7 GB free | Nightly replay and mutation shards | Capped second client |

Flow:

```
Outcome card (contract + counterexample)
  -> Lease (one writer per path set)
  -> Builder (own worktree)
  -> tools/verify pr (required check)
       red   -> back to Builder
       green -> Reviewer (other model family, exact SHA)
  -> Merge + proof.json
```

- Games defines acceptance first; writers build; Studio owns visual evidence; Loops reruns and reviews the exact SHA with a different model family (Default, Games).
- Neon adds: Default profile owns the portable factory tooling; Loops only takes nightly fuzz and soak once the first four gates pass on main.
- Serialize edits to shared scenes, project.godot, protocol.gd and sim_store.gd; fan out after (Default, Neon).

## 5. State, leases and proof

Do this: the card holds intent, Git and CI hold evidence, and nothing lives only in chat.

1. **One card per outcome.** Observable acceptance plus one counterexample (Default's factory-contract). Orbit holds intent and dependencies (Games).
2. **Lease before writing.** A writer claims a path set. Overlapping claims are rejected (Games' lease-dispatch, Default's work-lease).
3. **Proof travels with the commit.** proof.json per PR run. Stale proof (older SHA) is rejected automatically (proof-check).
4. **Fixes go back to the original thread.** So the history of one outcome stays in one place (Games).
5. **Policy stays in the repo.** Games: 'Keep policy in repo CLI, not Hermes.' Default: 'Keep enforcement in repo code, not Hermes.'

```json
{
  "sha": "<head>", "base": "<main>",
  "tools": {"godot": "4.8-stable", "gdtoolkit": "<v>", "blender": "5.3.1"},
  "seed": 1234, "cases": {"run": 0, "passed": 0, "missing": []},
  "replay": {"contract": "coop-score-once", "first_divergence": null},
  "artifacts": ["<clip url>", "<junit url>"],
  "cost": {"tokens": 0}
}
```

## 6. Skills and plugins to build

Do this: build the four new ones first (contract-first, regression-capture, lease, proof-check). Reuse pstack for thinking; keep enforcement in repo code.

| Name | Kind | What it does | Trigger | Status | From |
| --- | --- | --- | --- | --- | --- |
| contract-first | Skill | Turns a ready card into a failing acceptance case plus a counterexample | Card marked ready | New | Games (Default: factory-contract) |
| regression-capture | Skill | Shrinks an escaped bug into a minimal failing fixture | Bug found after merge | New | Games (Default: factory-regression) |
| evidence-review | Skill | Reproduces the riskiest claim on a new SHA before review passes | New head SHA on a PR | New | Games |
| lease-dispatch | Plugin | Idempotent assignment; rejects overlapping writers | Dependency ready / dispatch | New | Games (Default: work-lease) |
| proof-check | Plugin | Rejects stale or incomplete evidence; checks required cases ran | CI done / PR updated | New | Games, Default |
| verify-pack | Skill | Runs repo gates and attaches a standard run report to card and PR | End of each build turn | New | Neon |
| gate-author | Skill | Scaffolds a tools/check_* rule with root-cause message and pass/fail fixtures | Called by correct | New | Neon |
| rule-eval | Skill | Runs rules and skills against real regression diffs; flags weak ones for deletion | Weekly or on a rule PR | New | Neon |
| godot-verify | Plugin | Godot adapter for verify-pack: import, headless, Blender, web proof | Repo has project.godot | New | Neon |
| golden-guard | Plugin | Blocks a PR that changes both behaviour and its golden or gate unless a separate owner approves | PR touches tests/golden or gates | New | R, from both Hermes risk notes |
| guard-mutation | Plugin | Nightly: disables one guard (score-once, closed gate) and expects red | Nightly | New | R, from Games and Default pilots |
| interrogate | Skill | Clarifies invariants and failure modes before design | Non-trivial feature | Exists (pstack) | Neon |
| architect | Skill | Sketches modules and seam contracts before code | Before build | Exists (pstack) | Neon |
| blast-radius | Skill | Maps file collisions and impacted tests | Before edit and merge | Exists (pstack) | Neon |
| correct | Skill | Turns repeated agent mistakes into structure | After a review finding | Exists (pstack) | Neon |
| no-comments | Skill | Strips narrative comments; Neon would keep INVARIANT and WIRE notes | Before handoff | Exists (pstack) | Neon |
| arena | Skill | Parallel candidates for design calls no tool can judge | Architecture, gameplay, art | Exists (pstack) | Neon |
| principle-* | Skills | Path-scoped guardrails, retired once automated | By file glob | Exists (pstack) | Neon |
| create-verification-skill | Skill | Generates a project-local verification skill | New repo onboarding | Exists (my skill list) | R |
| loop-on-ci / fix-ci | Skills | Watches PR checks and fixes failures | Red CI | Exists (my skill list) | R |
| nightfam-dev-loop, quota-route, tstack | Skills | Named by Hermes as reusable | - | Unverified (not in my list) | Games, Default |

Both Hermes profiles said to inventory pstack and tstack commands before wrapping them, so nothing is duplicated. Evals for the new skills: feed a stale SHA, zero tests and a broken guard, and expect each to fail (Games).

## 7. Where Hermes and Neon agreed and disagreed

| Topic | Agreed | Disagreed |
| --- | --- | --- |
| Start | One proven player outcome before more writers (Games, Default) | Neon: fix structure first (split field.gd, land the two branches) |
| First contract | Two players, host and join, retry | Games: Windmill Row in two browsers. Default: herd the last bot, score once |
| Comments | No blanket ban; keep invariant notes (all three) | Neon still lints out TODO and HACK on changed lines |
| Review | Artifacts are not enough; review authority, schema and test changes (all three) | - |
| Formal methods | Only where state transitions earn it (all three) | Neon puts a scoped Z3/TLA+ check on net/ changes in the merge path |
| gdUnit4 | - | Games: only after a 4.8 compatibility fixture. Default: use it for tests/integration. Neon: extend run.gd with auto-discovery |
| Biggest risk | Games and Default: the builder edits both the behaviour and the expected answer | Neon: swarms on a temporary harness and two unreconciled branches |
| Hosts | Mac hosts for captures and macOS export; Linux for headless | Neon said server8th and serverz2 were not linked; I found all six answering at the check time |

| Who | Said (verbatim) |
| --- | --- |
| Hermes Games | Build one command that proves a player outcome before adding workers. |
| Hermes Games | Reject blanket comment bans, lint for every correction and PR volume targets. |
| Hermes Games | Biggest risk: builder changes both behavior and expected answer. |
| Hermes Default | Start with two writers maximum; parallelize verification first. |
| Hermes Default | Biggest risk: the builder changes both behavior and the definition of success. |
| Hermes Default | If it stays green, stop scaling writers. |
| Neon (T3) | Too blunt for GDScript wire/sim code. |
| Neon (T3) | Videos and green tests won't catch architectural decay |
| Neon (T3) | Scaling automated swarms before retiring the dual-sim split |

R: take the Hermes order (contract and break-a-guard first) and Neon's prerequisites (split field.gd, land branches) in the same first week. They don't conflict.

## 8. Pitfalls

| Pitfall | Looks like | Fix |
| --- | --- | --- |
| Semantic diffusion | Any swarm or routine called a factory | It only counts if a required check proves a player outcome and fails on a broken guard |
| Builder grades itself | Same agent changes code and the golden | Separate owner for golden and gate changes; golden-guard |
| Green but blind | CI passes with a guard removed | Break-a-guard pilot, then nightly guard-mutation |
| Swarm conflicts | Writers collide on field.gd, boot.gd, run.gd | Leases by path set; serialize shared files; split god-files |
| Automating a temporary harness | Features pile onto app/playtest | Move rules into sim/ before scaling (Neon) |
| Stale proof | Review passed on an older SHA | proof-check rejects it; retest against current base |
| Config drift | Each host runs different tools | Pin by digest in versions files; tools/verify checks the pins |
| Runaway cost | Many writers, few accepted changes | Track cost per accepted change (Default: Ledger tracks it) |

## 9. Getting started checklist

Do this in order. Status as of 15 Dec 2026, 12:02pm NZDT: nothing ticked; I made no changes. Tell Wraith what's done and I'll update the page.

- [ ] Pick the first contract: last-bot score-once or Windmill Row (decision)
- [ ] Add a one-page AGENTS.md to botmob (30 min)
- [ ] Add factory.toml and tools/verify fast|pr|nightly wrapping today's CI steps (half day)
- [ ] Extend gdformat and gdlint to view/ and tools/*.gd (15 min)
- [ ] Add tools/boundaries.py with the sim, adapters, view and net rules (half day)
- [ ] Wire tests/headless/test_export_smoke.sh into CI (1 hr)
- [ ] Fail on engine script errors even when Godot exits 0 (1 hr)
- [ ] Golden replay of the contract with first-divergent-tick output (1 day)
- [ ] Break-a-guard pilot: disable score-once, confirm CI goes red (1 hr)
- [ ] Make factory/verify a required check on main; emit proof.json (1 hr)
- [ ] Separate owner for tests/golden, tests/replay and gate files (30 min)
- [ ] Land feat/web-dedicated-server, rebase feat/art-overhaul-v1, split field.gd (1–2 days)
- [ ] Build lease-dispatch and proof-check; start with two writers (1 day)
- [ ] Build contract-first and regression-capture; eval with stale SHA, zero tests, broken guard (1 day)
- [ ] Port the spec to a second repo (a web app) with Playwright fixtures (next)

## 10. Tools to integrate

In repo = seen in botmob today. In stack = from memory or my skill list. New = worth trying. Links load as of 15 Dec 2026; capabilities are from general knowledge unless noted.

| Tool | Status | Use it for | Link |
| --- | --- | --- | --- |
| Godot 4.8 headless | In repo | Import, headless cases, replay, export boot | https://godotengine.org |
| gdtoolkit (gdformat, gdlint) | In repo | GDScript format and lint (Neon: 4.8 grammar flagged UNVERIFIED in versions.json) | https://github.com/Scony/godot-gdscript-toolkit |
| Blender 5.3.1 headless | In repo | Asset export, validate, VAT bake | https://www.blender.org |
| GitHub Actions (self-hosted) | In repo | ci.yml, release.yml | https://docs.github.com/actions |
| pstack | In stack | Thinking skills listed in section 6 | https://github.com/cursor/plugins/tree/main/pstack |
| T3 Code, Hermes, Executor, Orbit, OmniRoute, Fabric | In stack | Threads, profiles, tool catalog, cards, routing, files | Own services |
| Playwright | New | Two-browser e2e for the web export; web projects' contracts | https://playwright.dev |
| gdUnit4 | New | Table-driven codec and state tests (4.8 support not verified) | https://github.com/MikeSchulze/gdUnit4 |
| ruff | New | Lint the Python tools (Neon) | https://docs.astral.sh/ruff/ |
| Z3 | Later | Scoped model check of seat, rejoin and receipt rules (Neon) | https://github.com/Z3Prover/z3 |
| gitleaks | New | Block secrets in commits | https://github.com/gitleaks/gitleaks |
| OpenTelemetry / Langfuse | Later | Run traces and cost per run | https://opentelemetry.io |
| promptfoo | Later | Evals for skills and rules | https://www.promptfoo.com |
| Bombadil | Later | Property-based tests for web UIs (poteto's team uses it) | https://github.com/antithesishq/bombadil |

## 11. What is not verified

- Whether main has branch protection or required checks today. I did not read the repo settings.
- Neon's audit details (line counts, 17 headless cases, gdtoolkit 4.5.0, branch contents) are its own reading of server8th's checkout, matched to main at bf3739f. I confirmed file names and ci.yml steps myself.
- Neon says it modified no files. Its thread opened no PR, but I did not inspect the server8th working tree.
- Hermes answers were design only: both said they did no repo or host audit. Host lanes are proposals, not tested capacity.
- Whether the skills Hermes named (nightfam-dev-loop, quota-route, tstack) exist. They are not in my skill list.
- gdUnit4 and gdtoolkit support for Godot 4.8.
- Maestri is left out of v2 because no one proposed a lane for it and its state is unverified.

## 12. Sources

- [stewnight/botmob (private)](https://github.com/stewnight/botmob)
- [Neon T3 thread: BOTMOB factory design v2 (server8th)](https://app.t3.codes/threads/40cc76c3-276d-49c3-a024-267d133fafa3/mcp%3Alaunch%3Aaeb3ce326237db2235fcbc097181796fe5ca7856da5342dbd5e04a2228a3b17f)
- [poteto: the last thing i'll say about software factory](https://x.com/poteto/status/2130046873268334977) (8 Dec 2026)
- [All Code Is Slop (Except Mine), Lauren Tan](https://www.youtube.com/watch?v=O_zcc6Xl12g) (14 Nov 2026)
- Hermes replies: Fleet Bridge threads fb-factory-design-20261215-games and fb-factory-design-20261215-default (hop 2 of 3). All read 15 Dec 2026, 12:02pm NZDT.

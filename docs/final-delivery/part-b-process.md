# Final Delivery Part B — Engineering process and team evidence

Every fact here comes from `gh` or `git` (IDs, dates, SHAs), checked on 10 Dec 2026 (release rows rechecked 13 Dec 2026). Times are UTC as GitHub shows them. Repo: https://github.com/vienggd/Food-order. Board: https://github.com/users/vienggd/projects/4. Handout: Final Delivery sections 3.2 and 4.2 (release/history table, two Issue/PR chains from different sprints, contributions, AI-use declaration).

## B1. Release / history table

| Step | Branch / tag | PR | Merged (UTC) | Commit on `main` | Notes |
|---|---|---|---|---|---|
| Sprint 1 release | `sprint-1` -> `main`, tag `v0.1.0-sprint1` | [#46](https://github.com/vienggd/Food-order/pull/46) (vieng author, ninja approved) | 2026-11-21 14:20 | `12c1052` | F-01..F-04 |
| Lab 5 releases | `lab-5` -> `main` | [#78](https://github.com/vienggd/Food-order/pull/78), [#80](https://github.com/vienggd/Food-order/pull/80), [#82](https://github.com/vienggd/Food-order/pull/82), [#84](https://github.com/vienggd/Food-order/pull/84) | 2026-11-22 (09:37, 13:37, 13:51, 16:55) | `e3a4a84`, `6cace22`, `ca0ce13`, `b71cdb2` | Docker, CI, deploy workflow, cloud URL, report |
| Lab 6 releases | `lab6` -> `main` | [#168](https://github.com/vienggd/Food-order/pull/168), [#181](https://github.com/vienggd/Food-order/pull/181) | 2026-11-26 16:36, 20:19 | `163fdb7`, `39bda5e` | 9 Sprint 1 defect fixes, then the #132 queue header fix |
| Sprint 2 release | `sprint2` -> `main`, tag `v0.2.0-sprint2` | [#210](https://github.com/vienggd/Food-order/pull/210) | 2026-11-27 16:55 | `df6db99` | F-05..F-08, F-09 server + picker, F-11 |
| Lab 7 release | `lab7` -> `main` | [#216](https://github.com/vienggd/Food-order/pull/216) | 2026-11-27 17:13 | `704a66b` | C-1: at most 15 items per order |
| Lab 6 documents | `lab6` -> `main` | [#217](https://github.com/vienggd/Food-order/pull/217) | 2026-11-27 17:25 | `3fe4d28` | UAT accepted |
| Release candidate | tag `v0.3.0-rc1` | Lab 7 docs [#231](https://github.com/vienggd/Food-order/pull/231)..[#235](https://github.com/vienggd/Food-order/pull/235) | 2026-11-28 | `92dae6e` | deploy run `46132458828` success |
| Sprint 3 release | `sprint3` -> `main`, tag `v0.4.0-sprint3` | [#245](https://github.com/vienggd/Food-order/pull/245) (vieng author, ninja approved, CI `test-and-docker` success) | 2026-11-28 13:49 | `17211cf` | F-10, F-12, F-09 E2E, NFR-09; deploy run `46151557649` success, revision `food-order-00019-gpq` |
| Final staging | `final` (from `main` `17211cf`) | [#250](https://github.com/vienggd/Food-order/pull/250), [#252](https://github.com/vienggd/Food-order/pull/252), [#254](https://github.com/vienggd/Food-order/pull/254), [#256](https://github.com/vienggd/Food-order/pull/256), [#258](https://github.com/vienggd/Food-order/pull/258) and this Part A/B/C PR | 2026-12 | `final` tip `559b225` when written | documents only, no code change |
| Final release | `final` -> `main`, tag `v1.0.0` | [#261](https://github.com/vienggd/Food-order/pull/261) (vieng author, ninja approved) | 2026-12-10 16:12 | `ab63b62` (tag `v1.0.0`) | Deploy demo run `48589835132` success (16:12–16:18), revision `food-order-00020-8ss`. Redeploy run `49111642869` (manual, same `ab63b62`, 2026-12-13 12:50–12:55) success, revision `food-order-00021-9xr`. Later docs-only PRs into `final`: [#263](https://github.com/vienggd/Food-order/pull/263), [#265](https://github.com/vienggd/Food-order/pull/265) |

Merge rule used throughout: normal merge commits, never squash; the author never approves their own PR; protected `main` needs a PR and 1 approval. Of 132 merged PRs, 130 have an approval from the other student. The 2 without one are #13 and #15 (both by vieng, 5 Nov, before the review rule was in place).

## B2. Issue/PR chain 1 — Sprint 1, F-03 Place order

| Link | ID / commit | Date (UTC) | Who |
|---|---|---|---|
| Issue | [#4](https://github.com/vienggd/Food-order/issues/4) F-03 Place order, my orders, order detail | created 2026-11-05 19:18 | created by vieng (sprint planning), assigned to ninja |
| Branch | `feature/F-03-orders` (head of PR #26) | 2026-11-05 | ninja |
| Contract before code | `3178514` docs(F-03): orders contract - SDS, API, AC, test spec (now `docs/sprint_1/sprints/sprint-1/F-03-orders.md`); `b1c5f6a`, `2e843ae` align the order JSON with F-04 | 2026-11-05 20:36–20:37 | ninja |
| RED / GREEN (cart reducer) | `429919a` [red] TEST-F03-17..18 -> `6325a4e` [green] | 2026-11-05 20:49 | ninja |
| RED / GREEN (order API) | `e922626` [red] TEST-F03-01..16, 21: 29 failed (`docs/sprint_1/evidence/tdd/F-03-red.txt`) -> `13a2651` [green]: 29 passed (`F-03-green.txt`) | 2026-11-05 20:50 -> 20:57 | ninja |
| Pull request | [#26](https://github.com/vienggd/Food-order/pull/26) into `sprint-1`, "Closes #4" (linked: #4 is closed by #26) | created 2026-11-05 20:59 | ninja |
| Review | vieng APPROVED: ran `npm test` (server 63, client 5), `npm run build`, and the E2E branch locally (16 Playwright passed) | 2026-11-05 21:02 | vieng |
| Merge commit | #26 merged into `sprint-1`, merge commit `2244619`; Issue #4 closed | 2026-11-05 21:02 | |
| Follow-up review with a real blocker | [#39](https://github.com/vienggd/Food-order/pull/39) (ninja): vieng CHANGES_REQUESTED 21:36 (`npm run build` failed, TS2345 in `server/src/orders/routes.ts`), fixed, APPROVED 23:42, merged `6a02f6c` | 2026-11-05 | vieng |
| Board | card #4 in **Done** (project 4) | checked 2026-12-10 | |
| Release | [#46](https://github.com/vienggd/Food-order/pull/46) `sprint-1` -> `main` (`2244619` is in it), tag `v0.1.0-sprint1` on `12c1052` | merged 2026-11-21 14:20 | vieng author, ninja approved |

## B3. Issue/PR chain 2 — Sprint 3, F-12 Login rate limit (with a race found in review)

| Link | ID / commit | Date (UTC) | Who |
|---|---|---|---|
| Contract before code | `4f204e5` contract `docs/sprint_2/sprints/F-12-hardening.md` (AC-12.1..12.8), in [#106](https://github.com/vienggd/Food-order/pull/106), ninja APPROVED, merge commit `36ccb23` | 2026-11-25 03:10 | vieng / ninja |
| Issue | [#222](https://github.com/vienggd/Food-order/issues/222) S3-2: F-12 Login rate limit code (TDD) | created 2026-11-27 17:44 | vieng |
| Branch | `sprint3-vieng-f12` (from `sprint3`, named in the issue) | 2026-11-27 | vieng |
| Schema | `0a90248` `login_failures` table and migration | 2026-11-27 17:36 | vieng |
| RED / GREEN | `059da4f` [red] TEST-12.1..12.7: 5 failed, 2 passed (`docs/sprint_2/evidence/tdd/F-12-red.txt`) -> `c081f18` [green] 429 `RATE_LIMITED` + `Retry-After`; `5d0fb96` login page lock message + E2E TEST-12.8 | 2026-11-27 17:37 -> 17:44 | vieng |
| Pull request | [#223](https://github.com/vienggd/Food-order/pull/223) into `sprint3` (linked: #222 is closed by #223) | created 2026-11-27 17:44 | vieng |
| Review: blocker | ninja CHANGES_REQUESTED: the code read the failure count, then checked the password, then saved the failure, with no lock. 20 parallel wrong logins for one email gave 20 × 401 and 0 × 429, so NFR-08 could be bypassed. Asked for a per-email lock and a new test | 2026-11-27 17:51 | ninja |
| Contract amended first | `c05957e` contract v1.1 adds AC-12.9 / TEST-12.9 (parallel logins) | 2026-11-27 17:52 | vieng |
| RED / GREEN (race) | `b93d52b` [red] TEST-12.9: 1 failed, 7 passed (`F-12-parallel-red.txt`) -> `19f074c` [green] per-email `pg_advisory_xact_lock` around count, password check and insert: 8 passed (`F-12-green.txt`) | 2026-11-27 17:52 -> 17:55 | vieng |
| Review: approved | ninja APPROVED on `a998dac` (ran TEST-12.9: fails on `b93d52b` with 20 × 401, passes on `19f074c` with five 401 and fifteen 429; checked the lock has no deadlock), then APPROVED again on `d9752a8` after the `sprint3` merge (build, server 201) | 2026-11-28 10:38, 10:50 | ninja |
| Merge commit | #223 merged into `sprint3`, merge commit `a6c9645`; Issue #222 closed | 2026-11-28 10:50 | |
| Board | card #222 in **Done** (project 4) | checked 2026-12-10 | |
| Release | [#245](https://github.com/vienggd/Food-order/pull/245) `sprint3` -> `main` (`a6c9645` is in it), tag `v0.4.0-sprint3` on `17211cf`; deploy run `46151557649` | merged 2026-11-28 13:49 | vieng author, ninja approved |
| Live check | S3: tries 1–5 → 401, 6–7 → 429 with `Retry-After: 900`; S4: 20 parallel wrong logins → exactly 5 × 401 and 15 × 429 (revision `food-order-00019-gpq`, `docs/sprint_3/release-notes.md` on `sprint3`, PR #247) | 2026-11-28 | vieng |

Why this chain: it shows the whole loop, including a review that found a real security hole, a contract change before the fix, and a new failing test before the fixed code.

## B4. Contributions

Counts from `gh pr list --state merged` (132 PRs) and `gh issue list --state all`, 10 Dec 2026.

| Measure | ninja (Dechayut Panyawutvorakul, `NinjoMUDA`) | vieng (Garunyapas Danpitakkul, `vienggd`) |
|---|---|---|
| Merged PRs written | 49 | 83 |
| ... into `sprint-1` / `sprint2` / `sprint3` | 12 / 12 / 4 | 14 / 13 / 5 |
| ... into `lab-5` / `lab6` / `lab7` | 2 / 11 / 8 | 7 / 11 / 7 |
| ... into `main` (releases) / `final` | 0 / 0 (this PR is open) | 21 / 5 |
| Merged PRs approved (as reviewer) | 81 (of vieng's 83) | 49 (all of ninja's 49) |
| Reviews with "changes requested" (on merged PRs) | 7 | 6 |
| Issues opened | 40 | 69 |

Issues from the other team (EN-009_P3, Lab 6 UAT): `songt888` 7, `stickkersz` 6.

| Area | ninja | vieng |
|---|---|---|
| Sprint 1 | F-02 browse menu (#23), F-03 orders (#26, #27, #39, #48), Docs B (features, traceability), Docs D (plan), SDS sections 3–4 | F-01 auth (#22), F-04 accept (#24), E2E for F-01/02/04 (#25), setup (#18), SRS, SDS, release PR #46 |
| Sprint 2 | F-06 cancel/reject (#102, #120, #144), F-07 fulfilment (#144), F-09/F-11 contracts (#118) and code (#147, #151, #158) | F-05 menu management (#95, #113), F-08 payment (#115, #136, #154), F-10/F-12 contracts (#106), living docs, release PR #210 |
| Sprint 3 | F-09 picker E2E (#226), NFR-09 axe + keyboard and UAT fixes #130/#131/#133 (#227), flaky locator fix (#239), traceability and features v4 (#237), review that found the F-12 race (#223) | F-10 sales summary (#221), F-12 rate limit (#223), SRS/SDS and release notes (#241, #244, #247), release PR #245 |
| Lab 5 / 6 / 7 | Lab 6 Part B (UAT of the partner app); Lab 7 C-1 contract and code (#103, #112), metrics, live checks L1–L8 (#229) | Lab 5 cloud, CI and deploy; Lab 6 test plan, triage and fixes; Lab 7 readiness and report |
| Final delivery | Parts A (completion table), B, C (this PR) | README (#252), UAT re-test pack (#250), Parts D and E (#254), PDF script (#256), cover (#258), release `v1.0.0` ([#261](https://github.com/vienggd/Food-order/pull/261), `ab63b62`), v1.0.0 test run and live checks (#263) |
| Review | reviews vieng's PRs with a "What I checked" comment | same for ninja's PRs |

## B5. AI-use declaration (short)

Both students use Claude Code worker sessions (one per student) to draft contracts, tests, code and documents and to write review comments; vieng's side also used Antigravity with Playwright. Every PR is reviewed and merged by the other student's side. UAT runs recorded in Lab 6 that were AI-driven are labeled as such in their records. In the Sprint 3 live checks no AI typed a password. No passwords, tokens or secrets are stored in the repo, Issues or PDF.

## Release facts (after `v1.0.0`)

- Final release PR [#261](https://github.com/vienggd/Food-order/pull/261) `final` -> `main`, merged 2026-12-10 16:12 UTC as `ab63b62`, tag `v1.0.0` = `ab63b62`. Deploy demo run `48589835132` (push, success), revision `food-order-00020-8ss`. Redeploy for the final checks: Deploy demo run `49111642869` (workflow_dispatch on `main` `ab63b62`, 2026-12-13 12:50–12:55 UTC, success, smoke test passed), revision `food-order-00021-9xr`.
- Final test run, UAT re-test by EN-009_P3 (12 Dec, [songt888/event-registration-system#280](https://github.com/songt888/event-registration-system/issues/280), finding [#266](https://github.com/vienggd/Food-order/issues/266)), redeploy check and video link: see Parts A, C, D and E.

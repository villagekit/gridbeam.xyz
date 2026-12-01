---
title: "M3: dependency upgrades"
status: todo
parent: 1783931160f2
blocked_by: f7a700a3e482
---

## Goal

Every dependency is current (Next, React, Chakra, `motion`, `@villagekit/*`, the toolchain), with the ledger still clean: an upgrade that introduces a difference is a regression like any other. The operator wants this after parity and before release.

## Scope

To be planned when M2 closes: the upgrade order, the breaking changes each major brings, and a fresh `pnpm audit:pages` and `pnpm audit:dom` pass after each.

## Seams under test

The existing tests; the screenshot and DOM pairs as the regression check.

## Exit demo

`pnpm outdated` reports nothing the operator wants upgraded, `pnpm check` is green, and the ledger shows no new `open` or `regression` item.

## Out of scope

The release.

## Outcome

## Log

- 2026-09-11: GitHub reported 46 Dependabot alerts on main at the push of 339b80c (22 high, 20 moderate, 4 low): https://github.com/villagekit/gridbeam.xyz/security/dependabot. They are this milestone's input; an alert on a package a route depends on may pull that upgrade forward into M2 as a slice, with the ledger as the regression check.

- 2026-12-02: The alerts have grown. At the push of `39c5b04` on 2026-12-01 GitHub reported 86 on `main`: 3 critical, 38 high, 36 moderate, 9 low. `pnpm audit` at that commit on 2026-12-02 counts 5 critical, 42 high, 46 moderate and 9 low. Its five critical: three on `next@15.5.18`, remote code execution, two of them in the image optimization API, patched in 15.5.24 and 15.5.28; `proxy-addr@2.0.7` under `@opennextjs/cloudflare`; `cross-spawn@7.0.6` under `@dotenvx/dotenvx`. Dependabot holds a branch on the origin for `next` 15.5.24 and one for `@opennextjs/cloudflare` 1.20.2. A bump of `next` inside 15.5 is not a major, so it can be this milestone's first slice, or one pulled forward as the note of 2026-09-11 allows. No plan was minted for it: the release waits on this milestone. Read while judging kipu's plan `dd01b311bf56`.

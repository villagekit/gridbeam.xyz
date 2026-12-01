---
title: CI's build step green on a push
status: todo
priority: medium
worker: opus
---
GitHub's `check` workflow has failed at its `pnpm build` step on each of its last forty pushes to `main`, from 2026-09-27, while `timeout 900 just check`, which runs the same build, is green on the dev box at the same commit. The record calls it flakiness (`0b45bd65b468`, Log), and forty runs in a row say it is not. Until it is green a push to `main` proves nothing on CI. Found while judging kipu's plan `dd01b311bf56`, whose push here was one of the forty.

## Work

Find why the build fails on GitHub's runner and not here, and fix it.

- Read on 2026-12-02 from GitHub's public API: the forty newest runs of `check.yml` on `main`, 2026-09-27 to 2026-12-01, each ended `failure`. At `39c5b04` the failing step is `Run pnpm build`, exit 1, and install, lint, typecheck and test pass before it.
- At `39c5b04` on the dev box on 2026-12-02, `timeout 900 just check` exited 0 twice: in the checkout, and in a fresh clone with no `.env` after `CI=true pnpm install --frozen-lockfile`. So a clean tree is not the cause.
- Both ran on Node 22.22.2, the dev box's. The runner takes its Node from `.nvmrc`, 24.15, which the dev box does not hold. Test the build on that Node first.
- No agent can read the job's log: it wants a GitHub login, and none is given. Where Node 24.15 builds too, name what the runner still differs in (its memory, its network at build) and test each.
- `Workers Builds: gridbeam-landing`, Cloudflare's build, fails on each push as well. Say in the Outcome whether it shares the cause.

Verify first: that the runs still fail, at `https://api.github.com/repos/villagekit/gridbeam.xyz/actions/workflows/check.yml/runs?branch=main`.
Docs: a note on `0b45bd65b468` that names the cause, since its Log says flakiness.
Not this slice: connecting or mending Cloudflare's build, which the release owns (`a4df2bf79395`). The dependency alerts, which `5802bbc9d984` holds.

## Seams under test

None pure: the seam is the workflow's run on GitHub's runner.

## Done when

- the Outcome names the cause, with the command that shows it
- the `check` run at this plan's push ends `success`, read at `https://api.github.com/repos/villagekit/gridbeam.xyz/commits/<sha>/check-runs` after the push
- `timeout 900 just check` is green

## Outcome

## Log

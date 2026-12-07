+++
title = "MR CI from 8 Minutes to Under 1: Local Sign-off for the AI Agent Era"
date = 2026-12-14T00:00:00+09:00
draft = false
tags = ["ci-cd", "gitlab", "ai-agent", "local-ci", "developer-productivity"]
description = "When AI agents open dozens of MRs a day, should every one run the full test suite? An experiment with a local sign-off that cut MR CI to under a minute."
+++

28 merge requests in a week. 58 MR pipelines. 8 minutes 20 seconds each.

Those are my numbers since I started working with an AI coding agent (Claude Code). An MR that changed one line of wording waited the same eight minutes.

When an AI agent produces dozens of MRs a day, is running the full test suite on every one of them still right? After running into it myself, I don't think so. So I emptied most of the MR CI and moved the tests elsewhere. This is still an experiment.

## The original setup

Putting the full test suite on MR CI is an old standard. A machine checks that the change won't break main before it merges, so reviewers look only at logic and main stays passing. When people opened a few MRs a day, the cost barely showed. You were waiting for review anyway.

My project was no different:

- MR pipeline: `make test` (Go unit tests, frontend lint, type checks and unit tests), a supply-chain vulnerability scan, SBOM generation
- Local hook right before MR creation: `make test` once more

Both went in with the same commit and a good intention: check locally first, then let CI confirm officially.

## What the numbers showed

| Item | Value (Nov 26 to Dec 3) |
| --- | --- |
| MRs / MR pipelines | 28 / 58 |
| MR pipeline median (wait + run) | 8 min 20 s |
| The same `make test`, local vs CI | 1 min 46 s vs 3 min 51 s |

There are twice as many pipelines as MRs because stacked MRs reran every time a lower layer changed.

Two things stood out.

**The same commit was tested twice.** Once locally, once again on CI. The CI run was more than twice as slow, and on a shared runner the queue time swung widely. One day a single job waited seven to ten minutes for a runner.

**Cost scaled with the number of MRs.** Working alone, the MR count itself is the bottleneck and hides this cost. With an agent, MRs become more numerous and smaller. The fixed cost on each one shows in full.

## The agent's objection, and the numbers

I worked through this with the agent, and at first it disagreed. I had asked whether we could check only syntax and build before an MR and leave tests to the release build.

> Running unit tests on MRs is the industry standard. If failures only surface at RC time, you have to hunt down which MR broke things.

Asked to look only at 2026 sources, it came back with the same picture. Many posts said agents had multiplied CI load; none proposed dropping pre-merge checks. Its alternative: keep MRs as drafts and run CI once when they're marked ready, using GitLab's `CI_MERGE_REQUEST_DRAFT`.

My reply:

> CI still runs for every MR. The point is that we get dozens of MRs a day and that cost is too high.

Draft/ready only trims repeated pushes inside one MR. The cost proportional to the MR count stays. The unit of the problem was the MR, not the push.

I asked one more thing: "Can you design this without measuring?" The numbers the agent came back with changed the direction.

- Dropping tests locally and running only syntax and build (lint, tsc, vet, build) took 2 min 6 s, slower than the full `make test` at 1 min 46 s. Go unit tests took 20 seconds.
- The thing to cut wasn't the local run. It was the MR CI repeating the same work twice as slowly.

The agent withdrew the ready-only plan there. Looking back, that exchange was the most useful part. Citing the standard is a fair objection, but whether its premise (MR volume bound to human speed) still holds only showed up in the numbers.

## The new setup

![The path of one MR, before and after](images/flow-en.webp)

I set the structure; the agent wrote the gate script and the CI config.

1. **Local sign-off at MR creation.** The local gate merges the branch with the latest main and runs `make test` once. On success it attaches a git note (`refs/notes/signoff`) recording when, by whom, and against which base and tree it passed, and pushes it. Once at MR creation, not per commit; once more on the last commit before merge if commits were added later.
2. **MR CI only checks.** No tests rerun. It checks the sign-off and the release-note fragment (changelog). Vulnerability scans run only when a lockfile or `go.mod` changes. A missing sign-off fails with what is missing, why, and which command to run.
3. **Post-merge main CI is the safety net.** The full `make test`, supply-chain scans and SBOM run after the merge. Nobody waits; a failure sends a notification and gets fixed or reverted. Back-to-back merges cancel the older run via `workflow:auto_cancel:on_new_commit: interruptible`, so only the newest main is tested.
4. **Release builds only when main CI has passed.** An RC build first checks the commit's main pipeline. Passed: skip unit tests, run build and e2e. Failed or missing: refuse with the reason.

Before the change, the MR and main pipelines ran the same tests. The only difference was which commit they tested. The MR pipeline tests the head commit of the MR branch; the main pipeline tests main after the merge. So an MR that passes can still break once it is combined with other MRs on main (we did not actually hit this case). After the change, I used that difference to split the roles: the local gate tests once against the branch merged with the latest main, MR CI only checks that record, and the full suite runs once on the merged main.

## Results

![Wait time before an MR can merge, before and after](images/wait-en.webp)

| | Before (weekly median) | After (measured) |
| --- | --- | --- |
| MR pipeline | 8 min 20 s, 6 jobs | 26 to 53 s, 2 jobs |
| Local gate at MR creation | already part of the wait | about 2 min 30 s (test on merged result + sign-off) |
| First main pipeline under the new setup | - | 7 min 15 s, passed |

The 53-second case waited 27 seconds for a runner busy with the main pipeline of an MR merged moments earlier; the MR jobs themselves took about 30 seconds. Automatic cancellation of the older main pipeline worked on back-to-back merges too.

Runner time per MR went from about 24 minutes to under one. Two and a half minutes locally when the MR is created, then merge almost right away.

## What I accepted

- **It runs on trust.** A sign-off only records that the commit passed locally; it can't prevent forgery. That's why the main CI safety net stays. If trust breaks down, the sign-off note can carry an SSH or GPG signature to verify who wrote it, or the `make test` job can come back to MR CI (a few lines of config). I haven't applied either yet.
- **Main CI can fail.** With the MR-time test gone, a failing main has to be fixed or reverted before anything else.
- **Local drift.** Anything that passes only locally is also main CI's to catch.

## What others do

Some teams have gone the same way. Rails 8.1 ships local CI (`bin/ci`) by default, and the official guide's sample config includes a sign-off step that puts a green check on the commit when every step passes ([Rails 8.1 announcement](https://rubyonrails.org/2025/10/22/rails-8-1)). Modern Treasury described local CI for developers and AI agents to cut feedback time, with cloud CI kept as a safety net ([Modern Treasury](https://www.moderntreasury.com/journal/reducing-feedback-latency-with-local-ci-for-developers-and-ai-agents)).

Others went the opposite way. Harness noted that PRs and CI runs multiplied after adopting agents, and chose a merge queue to keep pre-merge checks ([Harness](https://www.harness.io/blog/when-code-stops-being-the-bottleneck)).

What I did is less an industry standard than a growing convention among small, high-trust teams. A large team or a repo with many outside contributors may be better served by a merge queue or test impact analysis.

## Does AX need a different default?

Maybe full-suite-on-every-MR was the default for a time when MRs arrived at human speed. With agents, MRs become more numerous and smaller, and the fixed cost on each one no longer disappears into "waiting for review anyway."

What if we ran the tests once, at the point a person is already watching, and let MR CI only check that record? Could reclaiming the cost tied up in MR CI be one way to raise productivity in the AX era?

I don't know yet whether this worked only because we're a small team, or whether it could become a default for larger ones. For now I'll keep using it and watch how often the post-merge main CI fails. I'd like to hear how other teams are handling this.

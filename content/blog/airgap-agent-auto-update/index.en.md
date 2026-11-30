+++
title = "From Ten a Day to 50 in Two Minutes: Agent Auto-Update on a Network with No Internet"
date = 2026-12-09T00:00:00+09:00
draft = false
tags = ["auto-update", "air-gap", "code-signing", "unix", "deployment"]
description = "Making agents on several Unixes update themselves on an air-gapped network: signing, downgrade protection, swapping a running binary, a 50-node rollout."
+++

The agent I work on runs on every server, one per machine, and the networks those servers sit on usually have no route to the internet. So every new version first went through a transfer-in procedure to get the file inside, and then someone had to clear each server's security steps, log in and swap the binary by hand. That capped us at about ten machines a day, and at a site with a few dozen agents a single update took days. To get rid of that work I had an AI agent build auto-update, and as soon as the design started it was clear the starting point was nothing like the auto-update most people picture.

## Auto-update without an update server

Auto-update usually means a program asks an update server somewhere on the internet whether there is a new version, and if there is, downloads it and swaps itself out. Inside this network there is no way to reach such a server, and asking for a new firewall port or an outbound connection was off the table. So before any design work I pinned down the premise that only the existing one-way connections would be used: management server to master, and agent to master.

That means the first step of getting a release into the network has to stay with a person. The build pipeline signs the per-platform binaries and a manifest and packs them into one bundle; the network administrator brings that bundle inside and uploads it to the management server. That part is manual, and everything after it is automatic. The management server unpacks the bundle, checks the signatures first, and sends each master only the platform files its own agents actually use. Each agent periodically asks its master for the target version and, if it differs, downloads the file, verifies it and replaces itself.

![The path a release takes into the closed network and down to the agents](images/flow.webp)

All the platforms together make a bundle of over 100 MB, but the agents behind one master usually use only one or two platforms, so what actually moves inside the network is a few MB to a few tens of MB. Getting files to the master did not need a new channel either: a handful of new messages on the existing protocol were added to carry the file in 60 KB chunks, so one 7 MB binary takes about 115 packets.

## The master only carries files

It is tempting to think a closed network is safe by default, but the more I looked at the design the more it pointed the other way. If a master can tell an agent "replace yourself with this file", then taking over one master means running arbitrary code on every server under it. So the master and the management server only carry files, and what gets installed is decided by the release signature. Size, hash and signature are checked again at every hop, and no stage trusts that the one before it already checked.

The switch that turns auto-update off lives on the agent side for the same reason. The first proposal had it off by default and turned on from the master, but that would mean visiting dozens of machines one by one, which defeats the reason the work started. So the default became on, and turning it off is only possible in each server's local configuration. The master can neither turn it on nor off, so if a master is taken over the site still has a last way to say no.

## Picking the signature algorithm from the certification list

The options the AI agent laid out included sending just a hash and using HMAC, but anyone who can swap the file can swap the hash too, and HMAC would put the secret key on every agent, so both went. That left public-key signatures, and I settled on RSA-PSS (SHA-256, 2048-bit or larger) rather than Ed25519.

The main reason was that Ed25519 is not on the signature algorithm list of the domestic certification this software has to pass. Update verification counts as a security function in that evaluation, so an algorithm outside the list could fail it. The agent receiving updates does not link OpenSSL, so either algorithm would have had to be implemented by hand, and adding PSS on top of the existing RSA code was much smaller; verification runs only a few times per release, so Ed25519's speed advantage did not matter either. The AI agent wrote the implementation, and I moved on once I saw zero failures against the NIST CAVP and Wycheproof test vectors.

## Closing the road back to old versions

No internet also means no certificate chain and no external time source, so the public keys are compiled into the binary as constants. There are two, a primary and an offline backup; if the primary is ever compromised, the next release is signed with the backup.

The catch with signatures that never expire is that an old, once-signed version can be replayed at any time. The first design included an "allow downgrade" option, and when I had a second AI agent review it independently, it objected on exactly that point: the option would open a path back down to a build with a known vulnerability. Instead, like Uptane or Android's rollback index, the manifest carries a security counter, and the receiving side refuses any build whose counter is lower than the highest one it has ever run. The counter only goes up in releases that fix a vulnerability, and an operator rolling back by hand on site is left outside this rule.

## Swapping a running file by renaming only

The last step of an auto-update is replacing the running program with the new file, and that behaved differently on every platform. In the measurements the AI agent took directly on the build servers, overwriting a running file with `rename(new, X)` worked on Linux, AIX and Solaris, but on HP-UX the `rename` itself failed with `ETXTBSY`. Overwriting with `cp` was refused on Linux, AIX and HP-UX; only Solaris let the write through, and the process that was running died instead.

![What happened when the running binary was replaced, per platform](images/swap.webp)

Only one sequence worked on every OS: rename the running file to `X.old`, `rename` the new file into its place, then restart. The file contents are never touched, so no OS objected. If the restarted build passes a health check (process up, version, first sync) within 60 seconds, a single `X.old` is kept for rollback; if it fails, the new file is moved aside to `X.bad`, `X.old` is moved back and the agent starts again. A `kill -9` or a power cut can land in the middle of the swap, so a small journal file is written just before it and the next run uses it to clean up.

HP-UX had one more surprise. The stop target was taken from a PID file, but that PID belonged to the launcher that started the daemon, not to the daemon itself, so after the stop command finished the real daemon was still alive and the next deployment's copy failed with `Text file busy`. Now the stop command is followed by waiting until the process has actually gone before moving on.

## Rolling out to 50 at once

The last worry was everything happening at once. The first design included updating groups in order, but from the operator's side there was no need for an elaborate ordering; "no more than a few at a time" was enough. So I had group-ordered rollout dropped in favour of five concurrent update slots per master, with the rollout stopping automatically after more than two failures. Like Kubernetes' maxUnavailable, a slot is not released until the new build passes its health check.

![Rolling a good build and a failing build out to 50 agents](images/rollout.webp)

In the test results with 50 agents behind one master, a good build kept five updating at a time and finished all 50 in about 100 seconds. With a build deliberately made to fail its health check, only five tried it and all of them rolled back to the previous version, while the other 45 never downloaded it and stopped. Split across two masters with the failing build on only one, only that side stopped while the other side's 50 updated normally, confirming the problem does not spread beyond one master.

## Wrapping up

A person now handles only the first step of bringing the bundle into the network, and spreading it to dozens of machines, checking it and rolling back on failure is left to the agents. Agents installed before this have no update feature, so they still need one manual swap, but after that an update is just uploading the bundle to the management server and picking a target version. In the test environment, rolling out to 50 took under two minutes.

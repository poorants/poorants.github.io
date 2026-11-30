+++
title = "Once MCP Carries Skills and Files, Dev Environment Setup Shrinks to One Server"
date = 2026-12-04T00:00:00+09:00
draft = false
tags = ["mcp", "claude-code", "agent-skills", "architecture"]
description = "One MCP server holds 128 tools, yet skills still ship as a plugin and files go through one-time URLs. How November's MCP features will retire those workarounds."
+++

The MCP server we run is a single server with 128 tools. At the end of September we moved from stdio servers running on each person's machine to one remote server with per-user sign-in, and worrying about tool updates mostly went away. Two things still didn't fit in that one server, though: skills and files. Neither was something MCP could handle, so each time I asked an agent to build a workaround, and those workarounds now number four.

On November 24 Anthropic [announced a batch of new MCP features](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more), and reading through it felt like seeing our detours listed one by one. So in this post I pair each feature with why it exists and what it would replace on our server.

## Tool descriptions don't teach how the work is done

An MCP tool comes with a name, a description and an argument schema. That tells Claude what the server can do, but not the order in which we actually do things. Our issue board, for example, has a lock rule: once an issue enters review, only designated people can release it. That rule is too long for any one tool description, and it spans several tools.

So we put a short version in the server's `instructions` and wrote the full procedure as a skill. The catch was that skills don't ride on an MCP server. Skills, hooks and agent definitions shipped separately through a Git-backed plugin marketplace, and getting a new person ready grew to five steps: register the remote MCP server, log in to the Git CLI, set up Git credentials, install the plugin, and install a local binary.

![Today: the MCP server and the plugin ship separately](images/today.webp)

With two delivery paths, they drifted apart. The issue-board skill explaining the review lock lived only in one account's personal skills folder and never made it to the marketplace. The server already enforced the rule, while everyone else's Claude had no idea why an issue wouldn't release.

## Skills over MCP: skills move with the server

This is the first item in the announcement. It frames the motivation as tool names and descriptions telling Claude what a server can do, but not how to handle specific use cases — the same reason we wrote skills in the first place.

Skills over MCP is an extension that lets a server publish skills alongside its tools, and Claude loads a skill only when it's needed, keeping context use low. Skills update with the server, so there's nothing separate to install. For us, that means the issue-board skill ships with each server deploy and the plugin step drops out of onboarding.

The spec is simple. The server lists skills via `skills/list`, and each entry carries the SKILL.md frontmatter (`name`, `description`) plus a manifest of the skill's files with sha256 digests and sizes. The files themselves are read through the existing `resources/read`, and SKILL.md uses the same format as the skills we already put in the plugin, so ours can move over almost unchanged.

The convenience raised one concern. Today our skills live in a Git repo, so every change leaves a commit; once the server publishes them, their content could change on the server at any time. The spec handles this with those digests: user approval is bound to the manifest, so adding, removing or changing any file revokes the approval and the host has to ask again. There is also a rule that stops a same-named skill from one server silently replacing another server's skill.

## Files went through one-time URLs

The second workaround is files. An MCP tool call is ultimately JSON arguments, so uploading an attachment means either putting it in an argument as base64 or building another path. Base64 sends the whole file through the context window, which we wanted to avoid, so the agent built this instead.

A tool that accepts a file first answers with `{pending, run}` and returns a one-time upload URL. The URL contains 32 random bytes, works once, and expires after five minutes. Claude runs `curl` against that URL to upload the file, and the server picks the job back up once it arrives.

![Today's one-time-URL workaround vs. the File Uploads extension](images/upload.webp)

It works, but only in clients that can run `curl` in a shell, and whether the file gets uploaded at all depends on Claude reading the tool response and deciding to do it.

Reading the draft of the announced File Uploads extension, the flow turned out to be close to ours. The client calls the tool with only the file's name, type and size; the server answers `upload_required` with an upload address; the client uploads the bytes over HTTP and sends the same call again. The bytes never travel inside MCP messages, just as with ours. What changes is that the client does the upload itself instead of Claude running a shell command, and it asks the user before sending. So when this lands, we can keep the server-side upload-address issuing and swap `{pending, run}` for the standard response. It is still an experimental extension that hasn't even been proposed to the spec, though, and the announcement only says "rolling out soon."

## Confirmations and long-running jobs had their own workarounds

The other two features, Tasks and Elicitation, were in the MCP spec before; this announcement means Claude now supports them officially. Our server had workarounds for both.

Irreversible tools such as deletes first show what would change with `dryRun`, and only run for real when called again with the confirmation token from that step. With Elicitation, the server can pause mid-call and show the user a form directly, so the confirmation goes straight to a person instead of through Claude.

Long-running jobs were split into a `*_start` and `*_status` tool pair. Starting returns a job ID, and the status tool returns the result. I also had the agent add a hook that stops Claude from waiting by calling the status tool in a loop. Tasks moves this pair into the protocol: the server runs the job while Claude works on something else and picks up the result when it's ready.

| Today's workaround | Replaced by | Status (as of the November announcement) |
|---|---|---|
| Server instructions + plugin skills | Skills over MCP | Public beta |
| `{pending, run}` + one-time URL + curl | File Uploads | Rolling out soon (experimental extension) |
| dryRun + confirmation token | Elicitation | Generally available |
| `*_start`/`*_status` + no-wait hook | Tasks | Generally available |

## For now, we're waiting on the SDK

We haven't switched yet because the features aren't in the SDK. Our server is built on the official Go SDK v1.5.0, which follows the 2025-11-25 spec. Skills and Tasks need SDK v1.8.0 or later, and even that version doesn't implement them yet, so upgrading alone would gain nothing and we'd have to build them ourselves. So the SDK upgrade is on hold while we watch the release notes.

The clients have to catch up too. Skills over MCP shows up in interactive Claude Code, but not yet in the cloud sessions we use often, non-interactive runs like `claude -p`, or the Agent SDK. Moving skills to the server before then would make them disappear in those environments, so the plugin stays until they do.

## Once it's in the SDK, onboarding shrinks to one server

The plan is simple. When these features reach the official Go SDK, we remove the workarounds above and fold everything into the one server. Skills come out of the plugin and are published by the server; the one-time URL and `{pending, run}` become File Uploads; `dryRun` and the confirmation token become Elicitation; the `*_start`/`*_status` pair and the no-wait hook become Tasks. Elicitation is already in the current SDK, so it goes first, and the rest move as they reach the SDK.

The biggest change is a new developer's first day. Today, even after registering the remote MCP server, they still need Git login and credentials, the plugin and a local binary before Claude follows our rules. Once skills ride on the server, the plugin step disappears entirely, and registering the server brings the tools and the rules together. When a rule changes, one server deploy reaches everyone, with no one updating a plugin.

![Dev environment setup steps before and after the merge](images/onboarding.webp)

Moving the server to remote in September ended the chore of everyone keeping their tools up to date. Once these features land in the SDK, skills and files join it in one server, and developer onboarding and environment setup get much shorter than today. The mapping from each workaround to its replacement is already decided; now we're waiting on the SDK release.

## References

- Anthropic, [MCP servers can now ship skills, run tasks, and more with Claude](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) (2026-11-24)
- MCP, [Skills extension overview](https://modelcontextprotocol.io/extensions/skills/overview)
- MCP, [File Uploads experimental extension](https://github.com/modelcontextprotocol/experimental-ext-file-uploads)
- MCP, [Tasks extension overview](https://modelcontextprotocol.io/extensions/tasks/overview)
- MCP spec 2026-07-28, [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)

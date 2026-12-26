+++
title = "It Felt Like One Era Giving Way to Another: My 2026 Working with AI"
date = 2026-12-31T00:00:00+09:00
draft = false
tags = ["retrospective", "ai-agent", "claude-code", "knowledge-management", "developer-experience"]
description = "This was the year I felt the progress of AI firsthand. Days spent focused on one thing became days of handing off many things at once and checking them, and I built a brain, automation and dashboards to get through those days."
+++

If I had to name what I will remember most about this year, I wouldn't need to think about it: the progress of AI. Both my work and my personal projects changed more than I can easily put into words, and because I went through that change in my own days rather than in the news, it felt like standing in the middle of one era giving way to another. Before the year ends, I want to write down what changed and how.

The biggest change is how I spend a day.

On the morning of Christmas Eve I told an agent we should open-source my knowledge store, shipped a new beta of an app, looked for the reason a build server had become slow, changed how an app updates itself, and in the afternoon collected topics for this blog. I handed off ten new pieces of work that day. It used to be a day I would have spent holding on to one of them until it was done.

## When focus was the virtue

For most of my time as a developer, what I valued most was focus. Doing the job well meant picking one problem, going deep, and not letting anything else in until it was finished.

I worked with agents the same way until early this summer. The first post on this blog, in May, was about how to point an agent at exactly "that button" on a screen, so I was sitting it down next to me and pointing things out one by one.

A week later, though, I pasted in three issue links, wrote "take care of these," and left my desk. When I came back, two of them only needed a check before closing, and the third had a note explaining that the request was ambiguous, so the decision had been left to me. With the time spent changing code gone, what remained in my hands was handing off, checking, and deciding what came next. Nobody had asked me to, but I was doing a manager's job.

## Everything that had been hidden showed up at once

At first I thought finishing things faster would leave me with some room. It was the opposite. When one task takes days, you don't really see what is piling up behind it. Once the task in front started finishing quickly, the issues hidden behind it came out one after another. The annoyance I meant to fix someday, the documents that always got pushed back, the improvements I never dared to start all became things I could do now.

Finishing one thing also exposed the next bottleneck. Agents put up several changes a day, so an eight-minute check that had been set up for human speed started to block the work, and updating dozens of servers, which I would once have spread over several days, was no longer something I could leave as it was.

My personal projects went the same way. I had only ever built servers, and I ended up making Windows apps and a map service, and getting an app into a store. When I counted the commits in my personal repositories month by month, the change was right there. Most of them were made together with agents, and from autumn on the numbers are not comparable to the first half of the year.

![Commits per month in my personal repositories in 2026. It starts at 3 in January, grows to 489 in September and 855 in October, and stands at 754 for December as of the 26th](commits.en.webp)

## It became work I couldn't do without tools

Once even five or six things are running at the same time, I can't follow them in my head. How far I handed something off, what is waiting for me to check, why we decided it that way last week: if I leave those to memory, I soon lose track. So this year I built tools for doing the work almost as much as I built products.

Dashboards came first. They started with a screen showing how far a build or deployment had got, and led to a screen where the team looks at the backlog of issues and tasks together. Instead of going around asking about each piece of work, I could pick out on one screen only the things that were waiting for me.

Automation came next. For the things I used to look in on every time, such as server status, mailboxes and store reviews, small watcher jobs now look for me and message my phone only when there is something to say. The update notice I used to send whenever a new tool came out is gone, and so is the handover I used to give each person who joined.

## What helped most was the brain

If I could keep only one of the things I made, I would keep the brain. It is a knowledge store where the reasons behind decisions, the traps we ran into and the ways of doing things are collected as documents, and agents search it before they start working.

The hardest part of handing off many things was explaining. An agent forgets everything when its session ends, so handing off ten things meant explaining the background ten times. With the brain, the next task picks up what an earlier one worked out. The day I first set up Telegram alerts, I had the places where it got stuck written down, and the next day, in a different task, one line telling the agent to read that document was enough.

As the documents grew, the cost of finding them became the problem. Only after I brought a question that could take up to 27,000 tokens down to under 1,700 could I keep adding to it without worrying. There are now about 630 documents in my personal store alone, and my team shares a store of its own in the same way. In December I cleaned it up so other people could use it too, and released it as open source.

## What I got wrong after becoming a manager

The more I handed off, the more I also paid for skipping checks. In July there was a case where every test passed and the result was still wrong. In November I shipped two fixes for an app crash based on nothing but guesses, and only on the third attempt did I open the crash record and find the cause. In December I piled up about 250 commits over two days making a game, and when I first played it I couldn't tell from the screen what I was supposed to do, so I stopped the next day.

All three happened less because the agent did poor work than because I hadn't first decided what to check. As for games, I have since decided to build one in earnest only when a half-day prototype turns out to be fun.

## Closing the year

It isn't that focus is no longer needed. The focus I used to spend on each line of code now goes into choosing what to do first and seeing whether the result is right. I'm still not fully used to moving between many things in a day, so I expect to keep changing how I work, and the tools I use, next year as well.

Rereading what I wrote on this blog this year, the first few posts were about how to tell an agent what I mean, and more and more of the later ones were about how to trust the work I had handed off. That is how much my concerns changed in seven months. When I read this again around this time next year, the concerns I have now will probably look like quite an old story too.

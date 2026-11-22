---
title: "Agents change the math on dev tooling"
date: "2026-11-22"
description: "With agents as users, dev tooling is one of the most important investments a team can make"
summary: "With agents as users, dev tooling is one of the most important investments a team can make"
---

For most of my career, investing in dev tooling has been a bit of a hard sell. It's not that anyone wouldn't enjoy better tooling. It's that the return on the time is hard to quantify, especially for realistic test data, which is time-consuming to create and maintain. What I've seen on most teams is a handful of scripts that automate the easy, mundane parts, while the more in-depth tooling, like a complete local environment, either doesn't exist or stays pretty basic.

At Pine, we had a local environment built on a Docker Compose file that started our databases and core services. You'd take down the service you were changing and run it yourself so it joined the rest. It _worked_, but not many people used it. It was slow to boot, had no test data, ran with auth disabled, and ports collided if you used worktrees to work on more than one feature at once. Most of us just tested against our dev environment or relied solely on unit or integration tests.

We're a small startup and most of our time goes into building the product, so I could never justify making it better. Then coding agents came around, and I think they changed both sides of that math.

## More users

When I think about whether a tool is worth building, I'm roughly thinking about how many people will use it and how much time it saves each of them. Before, the users were our engineering team. Now our agents use it too, and on any given day there are way more agent sessions running than there are engineers. Even a tool that saves each session a few minutes adds up quickly.

What it saves has changed too. Without a good environment, my agent writes the code, runs the unit tests, and then hands it back to me to test the E2E piece. That last part is where I spend most of my time now. Writing code isn't the slow part anymore, reviewing and verifying it is. So I want a tool that lets the agent start the app, log in, click through the change and show me it works before I even open the PR.

## Way cheaper to build

Agents also help build the tooling. I may have to decide what a tool should do, review what gets written and test it against our real services. But the parts that usually make these projects drag on, like wiring up config for every service, writing test data for every state the app can be in and stubbing out every third-party API, are tedious and well-defined. That's exactly the kind of work agents are good at.

As the tool got better, the agent could use it to test its own changes to the tool, so each improvement made the next one faster.

It's cheaper to keep up too. Test data going stale was always one of the reasons not to have it in the first place. Now when the schema changes, updating it is a small task I can hand to an agent.

## Our new local environment

Our latest investment has been an improved local environment built with agents in mind first. It took about two days alongside my normal work. If you had asked me a few years ago, I'd have guessed over a month, and it would have sat at the bottom of the list forever.

Agents don't have the context a person has, and every time one has to stop and ask me for it, that costs time. If something is half broken, I'll poke at it until it works. An agent will usually find a way around it, like turning auth off or skipping a check, and then tell me it's done. So the tool answers those questions up front, with no prompts and searchable test data. That makes it nicer for people to use as well.

The biggest change is how long an agent can now work without me. It can start the app, test its change end to end and fix what it finds, all before it comes back to me. That used to be several back and forths where the agent sat waiting on me. Saving even a little of that on every session, across every agent we run, adds up to a lot of time. I'll go into how it works in a later post.

With agents as users, the math on dev tooling comes out very differently than it used to. I think tooling like this is now one of the biggest ways to elevate a team. Every agent on the team is only as useful as the tools it has access to, so better tooling makes every one of them better at once. That makes dev tooling one of the most important investments a team can make, not something to get to when there's spare time.

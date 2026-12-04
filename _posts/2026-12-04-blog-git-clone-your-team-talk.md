---
layout: single
title: "git clone your team: the agents meta repo pattern"
date: 2026-12-04
excerpt: "Slides, the recording, the demo repo and the references for \"git clone your team\", my talk at AI Coding Graz."
toc: true
toc_sticky: true
---

On 3 December I gave a talk at the AI Coding Graz meetup called "git clone your team: the agents meta repo pattern". The claim, in one breath: a coding agent forgets everything overnight, so a team should write down what it knows once, in a git repository that every agent starts from.

This post is the shortest one on this blog. It only ties the pieces together.

## The slides

[The slide deck](/presentations/2026-12-03-git-clone-your-team.html) is one self-contained HTML file. Arrow keys move, `f` goes full screen, `o` shows the overview.

The demo in the middle is not live. It is cut from recorded sessions, with a made-up company standing in for the code I am not allowed to show.

## The recording

The evening was streamed, and the recording is [on YouTube](https://www.youtube.com/watch?v=HsaYxsdBsgQ&t=4200s). My talk runs from 1:10:00 to 1:39:45; the link starts at the right spot. The same stream is also [on Twitch](https://www.twitch.tv/videos/2948104698?t=1h10m0s).

## The repo

Everything in the demo is in [github.com/Seylox/agents-meta-repo-starter](https://github.com/Seylox/agents-meta-repo-starter): the made-up company, its seven small repositories, mocked ticket and chat systems, and the thing the talk is about. It runs on a laptop, offline.

To try it, start your agent in an empty folder and say:

```
Clone github.com/Seylox/agents-meta-repo-starter here,
then read its README and set up this workspace.
```

## What the talk is built on

Three earlier posts hold the long versions:

- [In Which We Give Our AI Agent a Map (And It Stops Getting Lost)](/2026/03/05/blog-agents-meta-repo-pattern.html), the pattern as it looked in March.
- [In Which We Measure Software Engineering Before and After Agents](/2026/10/01/blog-measuring-software-engineering-before-and-after-agents.html), where the numbers in the talk come from.
- [In Which the Agents Meta-Repo Pattern Gets Its October 2026 Update](/2026/10/15/blog-agents-meta-repo-pattern-october-2026-update.html), the better starting point of the two pattern posts.

And three people who got to similar ideas without knowing about each other, which I take as a sign that the direction is not just mine:

- Karun Japhet at Sahaj Software, in [Structuring Claude Code for Multi-Repo Workspaces](https://sahaj.ai/structuring-claude-code-for-multi-repo-workspaces/): "a bootstrap repo that sits above all the other repos as the workspace root."
- Bernhard Woditschka, whose talk is called ["Agents forget. Repos remember."](https://woditschka.github.io/agentic-coding-reference/deck/slides.html?v=talk#/title) and comes with a [reference repo](https://github.com/woditschka/agentic-coding-reference).
- Daniel Griesser's [Ultimate](https://github.com/HazAT/ultimate): "A coding agent you specialize for the project you work on."

Different shapes, similar ideas.

The agent has forgotten the whole evening by now. That is fine. It is in the repo.

---
title: "Cultura TPS: a car community built by one person and their agents"
description: "How I took a personal project off paper in three months, with AI agents writing the code and me keeping architecture and review."
publishedAt: 2026-11-29
tags: [AI Agents, Cloudflare, Side Projects]
category: Architecture
---

![Cover: Cultura TPS, a car community built by one person and their agents. 620+ commits, about 70 production deploys, 23 ADRs, 3 months.](./cultura-tps-images/figure-1.png)

## One community, one person and a few agents

[Cultura TPS](https://culturatps.com.br) is a community for people in Brazil who love cars and motorcycles. Think of a Reddit just for car culture, with a garage for your vehicles and an events calendar. The tagline sums it up: "Car culture, from people to people."

It’s a personal project, built by me with AI agents from start to finish. In about three months that added up to more than 620 commits, around 70 production deploys and 23 architecture decision records (ADRs).

This article tells how it got off the ground: the decisions, what went wrong on day one and how I split the work with the agents.

## How the idea came up, and why TPS

The idea came from a problem. My car started giving me headaches, so I went and studied mechanics to understand what was going on and, without noticing, started to enjoy it.

I have a strong engineering background, so what hooks me is understanding how things are made and how they work. I started following car communities and content, and noticed something: Brazilian gearhead culture is huge, but it’s scattered across forums, pages, groups, Instagram and TikTok.

Call me crazy, but I wanted to try to bring the tribes together in one place. Made in Brazil, by a Brazilian, for Brazilians. That’s why the name is in Portuguese.

And TPS? It’s the throttle position sensor, which tells the engine control unit how far the throttle is open. People in the culture recognize it. The project started as Gearnet, but the name was too generic, and in October it became Cultura TPS.

## Planning with AI and deciding what not to build

I had wanted to build this for a while. The problem was the usual one: time. Doing everything by hand, alone, wasn’t going to happen. When I started using agentic coding seriously, I decided it was time to get it off paper.

Planning started as a conversation. I took everything that was in my head and dumped it into a chat with ChatGPT. Then I went through Claude and Gemini. In those conversations I mapped competitors, similar platforms and where I want the product to grow. The AI worked as an advisor.

The result was a "phase 0" spec, dated August 16. Its most important decision was what **not** to build yet: the first phase would be the community only, for free, and everything else could wait.

## Python in the morning, TypeScript by afternoon

I wanted to write the backend in Python, with FastAPI. This project is also a learning lab: I had worked with Python before and wanted to know the ecosystem better. Even with AI writing the code, I review everything, so learning the language mattered.

For hosting I chose Cloudflare, which has a generous free plan. But on the first day of code (August 23), I ran into the limits of Python on Workers, which runs on Pyodide. One problem after another.

The same day, I changed course. I kept the Python backend in a reference tag and set up a TypeScript monorepo: Hono for the API, Drizzle for the database and Astro for the web. TypeScript is fully compatible with Workers and I use it every day, so there would be no friction.

The lesson was cheap because it came early: test the platform before falling in love with the language.

## Compliance before the first post

The first production deploy, on September 6, had no posts at all. It had identity, consent, data subject requests and an audit trail. The community arrived two days later.

It looks like overkill for a personal project, but the flag was to be 100% Brazilian. A social network in Brazil handles personal data from sign-up, so the LGPD (Brazil’s data protection law) isn’t a detail to sort out later. From the start, the project treats privacy as a principle:

- versioned terms, privacy and cookie policies, with recorded acceptance;
- analytics only with consent;
- export of your own data and deletion requests;
- moderation with reversible, auditable decisions;
- metadata stripped from every uploaded image.

An honest caveat: this is engineering care, not a certification. The project’s legal review is still to be done.

## Architecture: everything at the edge

Cultura TPS runs entirely on Cloudflare, in TypeScript end to end:

- **Web:** a Worker with Astro rendering on the server and React islands only where there is interactivity. The site is designed mobile-first.
- **API:** another Worker, with Hono, organized by domain module (schemas, service and routes).
- **Data:** D1 (SQLite) with Drizzle, full-text search with FTS5 and media on R2.

![Architecture diagram: the browser talks to a web Worker (Astro SSR with React islands), which calls the API Worker (Hono) through a private binding. An AI assistant reaches the API through MCP and our own OAuth server. Only the API writes to D1 (SQLite) and R2.](./cultura-tps-images/figure-2.png)

Two rules hold the design together. First: the browser only talks to the site’s domain, and the web Worker forwards calls to the API through a private binding. Second: only the API writes to the database.

One decision I had to accept was D1 having no region in Brazil. It was recorded in an ADR, with the international data transfer treated as a conscious choice, not an accident. Today there are 23 ADRs, and every important decision has a record with the alternatives that were discarded.

## Garage, events and MCP

Beyond the basics of a community (posts, comments, votes and reputation), two parts stand out. The **garage** keeps each vehicle with its specs and a log of maintenance, expenses and upgrades. **Events** have a calendar by city and period, an attendance list and a calendar invite for those who confirm.

For developers, the most interesting part is **MCP in the garage**. The owner connects an AI assistant, such as Claude, and checks or records the vehicle’s history by talking to it. Access goes through our own OAuth server, with separate read and write scopes.

Why a website and not an app? Cost, plain and simple. I don’t want to pay the app stores right now, so I built a mobile-first website. If the project takes off, the app comes later.

## How I work with agents

I don’t have a team of specialized agents. Orchestration stays with the harness itself, and I switch between two modes: planning and building.

I delegate almost everything, including content creation. The technical posts follow a schedule I defined and are published through an editorial API. Events follow a mapping of mine and, for now, are reposts of public events.

Two things I don’t delegate:

1. **Code review.** I still do a lot of manual review: I read the code and ask for plenty of summaries. On top of that, I use cross-review between different agents, where one reviews what the other wrote.
2. **Architecture decisions.** The AI can propose an architecture, but I’m the one who decides whether it goes in.

For this to work, the repository is written to be read by agents. AGENTS.md sets the rules of the game: simplicity first (KISS and YAGNI), security and privacy criteria that block delivery, minimum accessibility requirements and mandatory regression tests for every bug. Each domain has a living document that describes how it works today.

## Where I am now

To be honest: the hard part now isn’t code, it’s people. Today the users are people I know, and the Instagram is just getting started. The next step is creating content to show what already exists and bring in the first users.

At this stage I have a friend as co-founder. He helps me map problems on the platform and will create content with me.

The growth plan starts regionally, in my state, with events and partnerships with people who already organize meetups. The rest stays open: the focus now is what already exists.

## What I learned

**Agents get the project off paper, not out of your head.** What changed was the time, not the responsibility. Architecture and review are still mine.

**Writing the repository for agents makes it better for people.** AGENTS.md, ADRs and living docs were written for the AI, and they work just as well for any developer who joins.

**Test the platform before choosing the language.** I lost a day with Python on Workers. It could have been a month.

**Deciding what not to build is the cheapest decision.** The phase 0 spec cut half the ideas, and that’s what made it possible to ship in two weeks.

**Privacy is cheaper at the start.** Putting consent, audit and data deletion in the first deploy cost less than fitting it all in later.

**Building is the easy part.** The code was ready before the users. The challenge now is a different one, and commits won’t solve it.

## Why it’s not just another project

Building got easy. With agents, almost any idea becomes a live product in a few weeks, and that’s why there are so many look-alike projects. Making things is no longer the differentiator.

What still costs is caring about what you build: deciding what stays out, reading the code the AI writes, treating privacy as a principle from the first deploy and thinking about who will use it. Cultura TPS isn’t just another project because it was born from a culture I genuinely care about, and caring for it is still my job.

## Timeline

![Timeline from the phase 0 spec on August 16 to the first users in November: first commit and switch to TypeScript on August 23, first deploy on September 6, community live on September 8, rename to Cultura TPS on October 17, OAuth and MCP in the garage on October 27.](./cultura-tps-images/figure-3.png)

What about you: what’s keeping your personal project on paper?

*Originally published on [Substack](https://dennervidal.substack.com/p/cultura-tps-a-car-community-built).*

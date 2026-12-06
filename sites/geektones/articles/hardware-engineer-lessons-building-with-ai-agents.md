---
title: What a 23-Year Hardware Engineer Learned Building With AI Agents
description: >-
  A career product-design engineer left Big Tech to build solo with coding
  agents. His 89-step pipeline shrank to 15, and the lessons apply to any
  builder.
type: standard
status: published
publishDate: '2026-12-06T12:31:10.765Z'
author: James Gray
tags:
  - Gadgets & Apps
  - AI coding agents
  - solo builders
  - LLMs
  - software development
slug: hardware-engineer-lessons-building-with-ai-agents
reviewer_notes: ''
source_url: 'https://drawsolve.com/blog/building-with-ai'
source_item_id: 6b12674c55a76e575e6274cc
source_title: I quit big tech to build with AI
generated_by: claude
featuredImage: /assets/images/hardware-engineer-lessons-building-with-ai-agents.webp
quality_score: 69
score_breakdown:
  seo_quality: 72
  tone_match: 55
  content_length: 90
  factual_accuracy: 78
  keyword_relevance: 52
quality_note: >-
  A well-structured, clearly sourced, practical article with good H2/H3 usage,
  but its title is a bit long and its tone is more analytical than fun and
  geeky. It covers only Gadgets & Apps (AI tools) and skips the site's gaming,
  anime, and internet-culture angles. Word count (794) falls just under the
  800-1200 range, and a few details are inconsistent, such as 'five months' of
  pipeline work alongside 'week 2'.
reading_time: 4
topics:
  - Gadgets & Apps
image_alt: >-
  Solo engineer reviews an AI-powered engineering calculator prototype beside
  handwritten technical notes.
---
A mechanical engineer with 23 years in hardware quit Big Tech in April to build his first real piece of software, solo, with coding agents. He posted the results on Hacker News this week, where the write-up collected 414 points and 231 comments. If you're wondering whether one person with domain expertise and an AI can ship something serious, his numbers are a useful reality check, and so are the parts that went sideways.

The project is DrawSolve, an engineering physics engine. Per the author's post (credited to Drawsolve), the setup is deliberately split in two: LLMs formulate symbolic residual equations, R(x) = 0, and an independent deterministic solver handles all the math and goal-seeking. The model proposes. The solver computes. That boundary is the smartest design call in the whole story.

## The numbers behind five months of solo building

The author reports more than 1,000 agent sessions and roughly 300k lines of code. The test suite is about 75% the size of the product itself. That last figure is worth pausing on. When an agent writes most of your code, tests stop being a nicety and become the thing that tells you whether yesterday's session broke today's work.

He also says he's happy to talk about preventing architectural drift across those 1,000+ sessions. Drift is the quiet problem of agent-driven development: every session makes locally reasonable choices, and over months they pile into a codebase nobody designed. If you build this way, expect to spend real effort on guardrails, not just prompts.

## Week 2 deleted most of his pipeline

The author calls this the most surprising part. He had spent five months on an 89-step stateless pipeline. In week 2 of the stretch he describes, newer frontier models made most of it obsolete. He refactored it down to 15 steps and deleted around 100k lines of code, and the engine got stronger across new domains.

It's a little painful to picture: months of scaffolding, gone. But it's also the most practical lesson here. Much of what you build around a model is a workaround for that model's current weaknesses. When the model improves, the workaround becomes dead weight.

### How to build so deletion doesn't hurt

These are my takeaways from his story, not his stated rules:

- Keep the part that doesn't change (his deterministic solver) separate from the part that will (the model-facing steps).
- Treat each scaffolding step as temporary and ask what it's compensating for.
- Lean on tests, so a 100k-line cleanup is a refactor rather than a gamble.

## Why domain expertise is the real edge

The author's core argument, as summarized in coverage of the post: AI is powerful leverage, but it removes easy work, amplifies domain expertise, and makes human judgment more important, not less.

Read that against his background. He isn't a career software developer. This was his first real software build. What he brought was two decades of knowing what a correct engineering answer looks like, and that's exactly what you can't outsource to an agent. An LLM will happily write a plausible equation. Knowing it's wrong is your job.

My take: this is the strongest argument for experts in other fields to start building. A designer, a lab tech, or a game modder who knows what "right" looks like in their niche has something a generic software team has to learn the slow way.

## What to hand the agent and what to keep

The split in DrawSolve is a decent template. The agent does the fuzzy, language-shaped work: turning a problem into equations. Anything that must be exactly correct, like the math and the goal-seeking, goes to a deterministic solver that doesn't guess.

If you're building something with AI, ask of each component whether a wrong answer is merely annoying or actually harmful. Harmful answers belong behind deterministic code and a test suite. Annoying ones can live with the model.

## The easy work disappears, and the hard work gets denser

The author's point that AI removes the easy work has a flip side. If agents handle the routine tasks, what's left in your day is decisions: architecture, tradeoffs, review. That's a more intense kind of work. Over 1,000+ sessions, that adds up, and it's worth planning for rather than being surprised by.

## Try this on your next side project

Pick one project and write down the single boundary where the model stops and exact code begins. Then write tests for that boundary before you write anything else. If a better model arrives next month and wipes out half your pipeline, you'll be glad you know which half was load-bearing.

The original discussion, including the author's replies on solver/LLM boundaries and the 89-to-15-step rebuild, is on Hacker News.

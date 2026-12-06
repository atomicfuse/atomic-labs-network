---
title: 'Eight Tech Giants Back Post-Quantum Encryption: What You Should Do'
description: >-
  Amazon, Apple, Google, Microsoft, OpenAI and others back NIST post-quantum
  standards. Here's what that means and the practical steps to take now.
type: standard
status: published
publishDate: '2026-12-06T12:32:13.553Z'
author: James Gray
tags:
  - Gadgets & Apps
  - post-quantum cryptography
  - encryption
  - cybersecurity
  - NIST
slug: tech-giants-back-post-quantum-cryptography-what-to-do
reviewer_notes: ''
source_url: 'https://openai.com/index/joint-statement-post-quantum-cryptography/'
source_item_id: 6b1115ce55a76e575e6273e4
source_title: Joint statement on transition to post-quantum cryptography
generated_by: claude
featuredImage: /assets/images/tech-giants-back-post-quantum-cryptography-what-to-do.webp
quality_score: 72
score_breakdown:
  seo_quality: 72
  tone_match: 62
  content_length: 90
  factual_accuracy: 82
  keyword_relevance: 55
quality_note: >-
  A clear, well-structured and carefully hedged explainer with practical advice
  and good H2 use, but the title is a bit long (~64 chars), the tone is more
  informative than fun or geeky for the audience, it is only loosely tied to the
  site's core geek topics (Gadgets & Apps), and at 772 words it falls just short
  of the 800-word target.
reading_time: 4
topics:
  - Gadgets & Apps
image_alt: Engineer installs a secure network module in a modern server rack.
---
Eight of the biggest names in tech just signed the same piece of paper, and it's about the math that keeps your passwords, bank logins and DMs private. Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement, published by OpenAI, endorsing the U.S. government's push for organizations to adopt NIST Post-Quantum Cryptography standards and speed up the move away from today's encryption methods.

You don't need a physics degree to act on this. Here's what the statement is about, why the alignment is unusual, and a short list of things you can actually do.

## What the statement actually says

Per OpenAI's post, the companies back the U.S. government's call for organizations to adopt the NIST post-quantum standards and accelerate migration. That's the core of it: pick the new standards, and move sooner rather than later.

The summary of the statement doesn't include a deadline, a technical roadmap or specific algorithm names, so I won't invent any. What it does show is a shared position from companies that normally compete hard with each other (and in a few cases, with each other's AI models).

## Why quantum computers worry cryptographers

Much of today's internet security relies on math problems that are brutally hard for ordinary computers. The concern, as the statement's framing puts it, is that quantum computing threatens current encryption standards. Post-quantum cryptography is the family of replacement methods designed to hold up against that kind of machine.

Think of it like swapping the locks on a building before someone finishes building a new kind of lockpick. You don't wait to see the pick work first, especially when some data needs to stay secret for years.

That last point is my own take, not something from the statement, but it explains the urgency: migrating huge systems takes a long time, so starting early is the whole game.

## Why this lineup is a big deal

It's rare to see Apple, Google, Microsoft, Amazon and Oracle lined up behind one technical recommendation. Add Cloudflare, which carries a huge slice of web traffic, and you've covered operating systems, browsers, cloud hosting and network infrastructure. The AI labs, OpenAI and Anthropic, are in there too.

It's reasonable to read that as a signal that these companies see the transition as a shared infrastructure job rather than a competitive feature. When the same standard has to work across phones, servers and networks, everybody benefits from picking the same one. That's my interpretation, but the lineup makes it a fair one.

The post also drew attention on Hacker News, where it collected 233 points and 155 comments, so the developer crowd is clearly paying attention.

## What you can do as an individual

Most of the heavy lifting happens inside the products you already use, which is good news. Your practical job is mostly keeping up.

- **Update everything.** Phones, laptops, browsers and apps are where vendors will roll out new protections. Turn on automatic updates.
- **Use a password manager and unique passwords.** This doesn't solve quantum risk, but it's the best cheap defense against the threats you face today.
- **Turn on two-factor authentication** wherever it's offered.
- **Watch your vendors' security notes.** When a service announces post-quantum support, that's a good sign.

## What you can do if you run a team or a project

If you maintain software, manage IT or run a small studio, the statement's message to organizations applies to you directly. A sensible starting point:

1. **Inventory where you use encryption.** Think TLS certificates, VPNs, stored backups, code signing, and any third-party services holding your data.
2. **Read up on the NIST standards.** They're the reference point the companies are endorsing, so they're the thing to plan around.
3. **Ask your vendors about their plans.** Cloud providers, payment processors and SaaS tools should have an answer.
4. **Prioritize long-lived secrets.** Data that must stay confidential for many years deserves attention first.
5. **Plan for gradual rollout.** Treat it like any other large upgrade: test, stage and monitor.

I can't tell you what this costs or how long it takes for your setup, because the statement doesn't say. Smaller teams will likely feel the complexity more, which is another reason to start the inventory early.

## The takeaway for your next update cycle

The most useful thing you can do this week is boring and effective: turn on automatic updates on your devices, and if you're responsible for any systems, start a simple list of everywhere encryption lives. When eight companies that rarely agree point the same direction, getting on the road early beats scrambling later.

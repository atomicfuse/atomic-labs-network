---
title: UTM 5 Gives Mac Virtual Machines Snapshots and a Disposable Mode
description: >-
  UTM 5 adds snapshots, disposable VMs, USB passthrough and experimental DirectX
  for Windows 11 on Apple platforms. Here's what changes for experimenters.
type: standard
status: published
publishDate: '2026-12-24T07:01:30.986Z'
author: Thiago Carvalho
author_id: thiago-carvalho
tags:
  - Everyday Tech Discoveries
  - UTM
  - virtual machines
  - Apple Silicon
  - snapshots
slug: utm-5-snapshots-disposable-vms-apple-virtualization
reviewer_notes: ''
source_url: 'https://github.com/utmapp/UTM/releases/tag/v5.0.8'
source_item_id: 6b2b73cd10c0bb514e7bdb30
source_title: UTM 5 brings snapshots and disposable VMs to Apple Virtualization
generated_by: claude
featuredImage: /assets/images/utm-5-snapshots-disposable-vms-apple-virtualization.webp
quality_score: 75
score_breakdown:
  seo_quality: 72
  tone_match: 85
  content_length: 66
  factual_accuracy: 82
  keyword_relevance: 68
quality_note: >-
  A friendly, well-structured tech explainer with clear H2/H3 headings and
  cautious sourcing, but at 707 words it falls short of the 800-1200 target, the
  title is a bit long (about 66 characters), and its fit with the site topics is
  limited to Everyday Tech Discoveries and some life-hack-style framing.
reading_time: 3
topics:
  - Everyday Tech Discoveries
image_alt: >-
  MacBook and iPad display virtual machines with saved and disposable states in
  a clean tech workspace.
---
UTM 5 is out, and it brings snapshots and disposable virtual machines to Apple's Virtualization framework, according to the project's release notes on GitHub. The release also adds USB passthrough, improved networking, and experimental DirectX support for Windows 11. It got attention on the Hacker News front page this week, where it picked up 103 points.

If you've never touched a virtual machine, here's the short version: a VM is a computer running inside your computer. UTM lets people on Apple hardware run Windows, Linux, and macOS in a window. Version 5 makes that a lot more forgiving.

## The angle: it's now safe to break things

The most useful change in this release isn't a speed boost. It's permission to make mistakes.

**Snapshots** let you save a VM's state and return to it later. Think of it as a save point in a video game. Before you install something sketchy-looking, change a deep system setting, or try a risky update, you take a snapshot. If it all goes sideways, you rewind.

**Disposable VMs**, described in the release as run-without-saving, take the idea further. You launch a VM, do whatever you like, and when you close it, the changes vanish. Nothing carries over to the next session.

That's a good fit for the use cases the release highlights: experimentation, security testing, and throwaway environments. Want to open a download you don't fully trust, or test a piece of software without cluttering your setup? A VM that forgets everything is a tidy way to do it.

## Why Apple Silicon users should care

The release arrives as Apple virtualization becomes more capable for developers, testers, and power users who want Windows, Linux, and macOS VMs on Apple Silicon. UTM's pitch has always been that it's a friendly front end for this kind of thing, and snapshots and disposable mode are features people tend to expect from more established virtualization tools.

It's hard not to see this as UTM closing a practical gap. Running a VM is one thing. Running one you're not nervous about is another.

## The rest of the feature list

Snapshots get the headline, but the release notes pack in more:

- **USB passthrough**, so a device plugged into your machine can be handed to the virtual one.
- **Improved networking**, which matters for anyone testing how software behaves on a network.
- **Experimental DirectX support for Windows 11**, aimed at better graphics inside Windows VMs.
- **Improved Linux graphics**.
- **Better iOS touch controls** and compatibility across macOS and iOS versions.

### A note on that DirectX label

The word "experimental" is doing real work. DirectX is the graphics technology Windows software leans on, so support for it in a Windows 11 VM is interesting for anyone who's wanted more than a bare-bones desktop. But a feature the project itself flags as experimental is one to try out of curiosity, not to build a workflow around yet. Fittingly, snapshots are the ideal safety net for poking at it.

## Not just for Macs

The release notes also point to improvements on the iOS side, including touch controls and compatibility across macOS and iOS versions. The coverage centers on Apple platforms broadly, so iPad owners curious about running a VM have something new to look at too.

## How to approach it

The release notes don't spell out a step-by-step setup, so check the project's GitHub page for specifics. As a general approach, though, the logic is simple:

1. Build a VM the way you normally would.
2. Snapshot it once it's in a clean, working state.
3. Experiment freely, and roll back when something breaks.
4. Use run-without-saving for anything you know is a one-off.

That clean-state snapshot is the habit worth forming. It turns a fragile setup into something you can reset in moments, rather than a weekend of reinstalling.

## The takeaway

Virtual machines have always been the grown-up version of "let me just try something." UTM 5 removes much of the cost of trying. If you've been putting off a Windows or Linux experiment on your Mac because you didn't want to wreck a working setup, a save point and a self-erasing mode are about the best excuses to finally start.

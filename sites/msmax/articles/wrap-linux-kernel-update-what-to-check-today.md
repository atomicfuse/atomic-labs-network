---
title: 'Dirty Wrap Linux Flaw: What to Check and Do Today'
description: >-
  A Linux kernel bug called Dirty Wrap lets ordinary users gain root. Here's
  what the report says, who's exposed, and the practical steps to take today.
type: how-to
status: published
publishDate: '2026-12-18T07:03:41.464Z'
author: Andrew Reed
tags:
  - Digital Security Simplified
  - Linux
  - kernel security
  - privilege escalation
  - patching
slug: wrap-linux-kernel-update-what-to-check-today
reviewer_notes: ''
source_url: 'https://seclists.org/oss-sec/2026/q4/1214'
source_item_id: 6b238ad010c0bb514e7bd408
source_title: Linux privilege escalation on every kernel from v4.20
generated_by: claude
featuredImage: /assets/images/wrap-linux-kernel-update-what-to-check-today.webp
quality_score: 72
score_breakdown:
  seo_quality: 74
  tone_match: 68
  content_length: 95
  factual_accuracy: 62
  keyword_relevance: 62
quality_note: >-
  A well-structured, practical, hedged security how-to with good H2 usage and a
  relevant description, though the title is short (~50 chars borderline), the
  CVE number format (CVE-2026-145930) and future-dated fixes are unverifiable,
  and the Linux server focus only partly fits the site's everyday-user audience.
reading_time: 4
topics:
  - Digital Security Simplified
  - apps
image_alt: >-
  Administrator checks a Linux laptop terminal for a kernel security update
  beside a small networked computer.
---
A Linux kernel bug nicknamed Dirty Wrap lets an ordinary, unprivileged user become root, and fixes shipped on 2026-12-14. If you run Linux on a server, a cloud instance, or a container host, you can check your exposure in a few minutes and know what to do next. This guide sticks to the practical side.

Everything here comes from the public disclosure, as reported via Seclists and discussed on Hacker News. I can't verify the technical details independently, so treat the disclosure and your distribution's own security advisory as the final word on exact version numbers.

## What Dirty Wrap is, in plain English

The flaw is tracked as CVE-2026-145930 and lives in kTLS, the Linux kernel's built-in support for handling encrypted TLS traffic. Per the disclosure, an unprivileged user can overwrite the cached copy of any file they're allowed to read. Linux keeps recently used file contents in memory (the page cache), and the bug lets an attacker alter that in-memory copy.

Why does that matter? If the attacker can rewrite the in-memory version of a file the system trusts, they can escalate to root. You don't need to understand the exploit mechanics to act on that. The takeaway is that a regular login on the machine can become full control.

The report says the issue spans kernels going back to v4.20, which dates to 2018, and has been confirmed on major distributions. That's a very wide net.

## Check whether you're exposed

The disclosure indicates the exposure depends on the kTLS module being available. Some AWS Ubuntu and SLES setups reportedly expose it by default, so don't assume your system is safe because you never turned it on.

Start with these checks in a terminal:

1. Find your kernel version with `uname -r`. Compare it to the patched releases listed in your distribution's advisory.
2. See whether the module is loaded: `lsmod | grep tls`.
3. See whether it's available to load: `modinfo tls`. If this returns details rather than an error, the module exists on your system and may be loadable.

If the module is present, assume you're in scope until your vendor says otherwise. Because the attacker needs a local account, shared machines, build servers, and anything running untrusted code deserve attention first.

## Patch first

The real fix is a patched kernel. Fixes shipped on 2026-12-14, so check your distribution's security channel for an update.

On Debian or Ubuntu-style systems, that usually means running `sudo apt update && sudo apt upgrade`. On Red Hat-style systems, it's `sudo dnf upgrade kernel`. SUSE users can use `sudo zypper patch`. Then reboot into the new kernel, since a downloaded update protects nothing until it's running. Confirm with `uname -r` afterward.

If your provider offers live patching, check whether this fix is included, but verify rather than assume.

## If you can't patch today, mitigate

The disclosure covers mitigation steps for the gap before you can update. The general approach for a module-based bug is to stop the module from loading. I'm describing the common technique here, so confirm the exact recommended steps against the original disclosure or your vendor before applying them.

A typical way to block a kernel module is to add a file such as `/etc/modprobe.d/disable-tls.conf` containing `install tls /bin/false`, then unload the module if it's currently in use with `sudo modprobe -r tls`.

Two cautions. First, anything that relies on kTLS will stop using it, so test on a non-critical machine if you can. Second, a mitigation is a stopgap. Schedule the kernel update anyway.

## Containers won't save you here

If you run Docker, Kubernetes, or similar, pay attention. The disclosure covers container-to-host risk, meaning code running inside a container may be able to reach the host. Containers share the host's kernel, so a kernel bug is everyone's bug.

In practice, that means patching the host nodes, not just rebuilding container images. Updating an image does nothing for a flaw in the kernel underneath it. On managed cloud services, look for your provider's node image updates and roll your node pools onto them.

## A sensible order of operations

If you manage several machines, triage them rather than treating them all the same:

- Machines that run code from multiple users or tenants, plus container hosts and CI runners.
- Internet-facing servers where a separate flaw could hand an attacker a foothold.
- Cloud images based on Ubuntu or SLES, given the default-exposure reports.
- Single-user machines that nobody else can log into.

The last group is lowest risk, because the attack starts from a local account. Low risk isn't no risk, though, so patch it in your normal cycle.

## Do this today

Run `uname -r` and `lsmod | grep tls` on every Linux machine you're responsible for, write down which ones need action, and start with the shared and container hosts. Install the kernel update, reboot, and verify the new version.

If you do only one thing, check your distribution's security advisory for CVE-2026-145930 and follow it.

---
title: "Enterprise config changes rarely get a Git workflow, so we built Elevion, an AI release agent"
tags: devops, ai, opensource
cover_image: docs/assets/social-preview.png
---

![Elevion: an AI release agent for enterprise configuration changes](docs/assets/social-preview.png)

Plenty of enterprise platforms let business teams build reports, workflows and configuration right in the browser. Getting those changes from a dev environment to production, though, is often still a manual download-upload-and-hope process:

1. Pull the change from the dev environment.
2. Upload it to test, then to production.
3. Hope nothing breaks.

No pull request. No history. No review.

The manual work is annoying. What actually costs money is what goes wrong quietly — a change loosens a filter and rows disappear from a report, or exposes a field that shouldn't be visible. Nobody notices until someone complains, and by then it's hard to say who changed what, or why.

At our company hackathon this week, Team Arbitra built **Elevion** to fix that. It's open source.

## What it does

Developers keep configuration in a Git repo. When someone opens a pull request, Elevion:

- **reads the change** and checks it against a set of rules;
- **runs the old and new versions side by side** and compares the results;
- **explains the difference in plain English**, citing the specific thing that changed;
- **scores the risk**: low-risk changes deploy automatically; risky ones wait for a person;
- **backs up before deploying**, verifies the change, and **restores automatically** if something breaks.

Here's a look at the kind of review it leaves on a pull request:

![Elevion reviewing a pull request](docs/assets/reveal-post.png)

A reviewer understands the impact in seconds, without digging through the underlying change themselves.

## The design rule we cared most about: the AI advises, code acts

We didn't want an AI agent with production credentials. So in Elevion:

- The AI component has **no credentials and no deploy tool**. It returns a structured review and nothing else.
- **Rules set the minimum risk; the AI can only raise it.**
- **Every AI finding must cite something real.** Anything that doesn't check out against the actual change is dropped before anyone sees it.
- **Anything uncertain fails closed.** If the model times out or returns junk, the change waits for a human.
- **Deploy, backup and rollback are plain, deterministic code**, with a record of every run.

That separation is what makes it safe to let low-risk changes deploy on their own.

## Where this goes next

What we built this week targets one platform. The underlying problem — no Git-based review before configuration reaches production — shows up across a lot of enterprise software, and that's where we're headed next.

More setup details, and a public demo, are coming as the project matures.

**Repo:** https://github.com/calfus-hackathon-ep26-h2/Arbitra. If it's useful, a ⭐ helps other teams find it.

*Built by Team Arbitra at Calfus. #hackathonep26h2*

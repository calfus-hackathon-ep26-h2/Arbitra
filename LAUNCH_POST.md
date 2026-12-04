---
title: "Oracle doesn't give BI Publisher reports a Git workflow, so we built Elevion, an AI release agent"
tags: oracle, devops, ai, opensource
cover_image: docs/assets/social-preview.png
---

![Elevion: the AI release agent for Oracle BI Publisher reports](docs/assets/social-preview.png)

If you work on Oracle Fusion, you know how a report reaches production:

1. Download the data model from DEV.
2. Download the report.
3. Upload both to TEST, in the right order, into the right folder.
4. Repeat for PROD.
5. Hope.

No pull request. No history. No review. Oracle itself says Git-based CI/CD for BI Publisher objects isn't supported out of the box.

The manual work is annoying. What actually costs money is what goes wrong quietly. A filter gets tightened and a few hundred suppliers vanish from a payables report. A join changes and the report now returns bank account numbers to people who shouldn't see them. Nobody notices until a business user complains, and by then nobody can say who changed what, or why.

At our company hackathon this week, Team Arbitra built **Elevion** to fix that. It's open source.

## What it does

Developers keep reports in a Git repo, stored unzipped so the SQL diff is readable. When someone opens a pull request, Elevion:

- **reads the change** and checks the SQL against fixed rules: sensitive columns, loosened filters, hard-coded IDs, slow patterns;
- **runs the old and new versions side by side** in a sandbox folder and compares the rows;
- **explains the difference in plain English**, with the file and line, or the rows, behind every claim;
- **scores the risk**: low-risk changes deploy to TEST automatically; risky ones wait for a person;
- **backs up before deploying**, test-runs the report, and **restores the old version automatically** if the new one fails.

Here's the review it leaves on a real-looking change:

![Elevion reviewing a pull request: Risk High, new filter removes 312 of 4,180 suppliers, now shows BANK_ACCOUNT_NUM, backup saved and rollback ready](docs/assets/reveal-post.png)

> **Risk: High (needs approval).** The new filter on `INVOICE_DATE` removes 312 of 4,180 rows: suppliers with no invoices in the last 90 days. The query now also returns `BANK_ACCOUNT_NUM`, which is sensitive. Data model and report paths are valid.

That one paragraph is the whole point. A reviewer understands the business impact in ten seconds, without opening the SQL.

## The design rule we cared most about: the AI advises, code acts

We didn't want an AI agent with production credentials. So in Elevion:

- The AI component has **no credentials and no deploy tool**. It returns a structured review and nothing else.
- **Rules set the minimum risk; the AI can only raise it.** A sensitive column is High risk whatever the model says.
- **Every AI finding must cite something real.** If it points to a line or row that isn't in the diff, it's dropped before anyone sees it.
- **Anything uncertain fails closed.** If the model times out or returns junk, the change waits for a human. Nothing uncertain ships.
- **Deploy, backup and rollback are plain, deterministic code**, with a record of every run.

That separation is what makes it safe to let low-risk changes deploy on their own.

## Try it without an Oracle instance

Most people reading this don't have a spare Fusion pod, so the repo has a demo mode that replays recorded Oracle responses:

```bash
git clone https://github.com/Arbitra/elevion.git
cd elevion
make demo
```

You'll see three pull requests play out: one auto-deploys, one is held for approval, and one breaks after deploy and is rolled back automatically.

## Where this goes next: every platform without a release pipeline

Oracle is where we started, not where we stop. The same problem shows up wherever business teams build reports, workflows and configuration in a browser and push them to production by hand:

- **SAP:** BusinessObjects reports and universes, SAP Analytics Cloud stories, BW queries. Transport tools move them but don't explain what changes in the data.
- **Salesforce:** reports, dashboards, Flows, permission sets. Many orgs still promote with change sets, and one Flow or sharing change can quietly alter who sees what.
- **Workday:** custom reports, calculated fields, business process configuration, moved tenant to tenant with no Git history.
- **ServiceNow, Power BI, Tableau, NetSuite:** update sets, semantic models, workbooks and saved searches that shift numbers downstream when they change.
- **More Oracle:** OTBI analyses and dashboards, and Oracle EBS.

None of this needs a new agent. Elevion's review, risk scoring, approvals, backup, rollback and audit trail don't depend on Oracle. Each platform plugs in through one small adapter (exists, download, upload, run, backup, restore), plus its own rules, such as a SQL dialect or a list of sensitive fields.

If your team lives on one of these platforms and moves changes by hand, we'd love issues and PRs. New SQL rules, sensitive-field lists and platform adapters are the easiest places to start.

**Repo:** https://github.com/Arbitra/elevion. If it's useful, a ⭐ helps other teams find it.

*Built by Team Arbitra at Calfus. #hackathonep26h2*

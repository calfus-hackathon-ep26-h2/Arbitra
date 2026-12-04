<div align="center">

<img src="docs/assets/social-preview.png" alt="Elevion: the AI release agent for Oracle BI Publisher reports" width="760">

# Elevion

**AI review and safe deploys for enterprise reports and configuration, starting with Oracle Fusion BI Publisher.**

Treat your Oracle reports like code: pull requests, plain-English review, risk scoring, backups and automatic rollback.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![CI](https://github.com/Arbitra/elevion/actions/workflows/ci.yml/badge.svg)](https://github.com/Arbitra/elevion/actions)
[![Python](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/)
[![Try in Codespaces](https://img.shields.io/badge/try%20it-Codespaces-black?logo=github)](https://codespaces.new/Arbitra/elevion)

<!-- Add a GIF of the PR comment appearing here once the demo is recorded: docs/assets/demo.gif -->

</div>

---

## What Elevion does

You change a report's SQL and open a pull request. Elevion replies on the PR with a comment like this:

> **Risk: High (needs approval).** The new filter on `INVOICE_DATE` removes **312 of 4,180 rows**: suppliers with no invoices in the last 90 days. The query now also returns `BANK_ACCOUNT_NUM`, which is sensitive. Data model and report paths are valid.

Then it does one of three things:

| Change | What Elevion does |
|---|---|
| Safe (e.g. a new non-sensitive column, no rows changed) | Deploys to TEST automatically and test-runs the report |
| Risky (rows disappear, sensitive data exposed) | Waits for a person to approve |
| Broken (the report fails after deploy) | Restores the backup automatically and explains on the PR what went wrong |

## Why it exists

Oracle Fusion has no built-in way to move BI Publisher content between environments. Teams download each data model and report from DEV and upload it to TEST and PROD by hand. That means:

- **No history.** Nobody can say who changed which SQL, when, or why.
- **Silent damage.** A tightened filter quietly drops rows, or a new column exposes salary or bank details, and nobody notices until a business user complains.
- **Broken links.** Deploy a report before its data model, or into the wrong folder, and it fails with "Data Model definition not found".
- **Drift.** People fix things directly in PROD, and environments stop matching.

Oracle is not alone. Many enterprise platforms let people build reports, workflows and configuration in a browser, but give them no Git-based review before changes reach production. Tools exist that copy files between environments. Elevion also **reviews and explains** the change before it moves.

## How it works

```
Pull request ─► Detect ─► Review ─► Decide ─► Deploy ─► Verify ─► Done
                 │         │         │          │         │
            changed DMs  SQL rules  risk      backup    test-run
            and reports  + sandbox  score     first     fails? ─► restore + explain
                         old vs new  │
                         + AI        └─ high risk or PROD ─► human approval
```

1. **Detect.** Finds the data models and reports changed in the PR. Repo folder paths map to catalog paths.
2. **Review.** Deterministic SQL rules (via [sqlglot](https://github.com/tobymao/sqlglot)) flag sensitive columns, loosened filters, hard-coded IDs and slow patterns. The old and new versions run side by side in a sandbox folder and the rows are compared. An LLM explains the difference in plain English, citing the file and line, or the rows, behind every finding.
3. **Decide.** Rules set a minimum risk level; the AI can raise it but never lower it. Low risk goes to TEST automatically. High risk, and anything bound for PROD, waits for approval.
4. **Deploy.** Backs up the target, uploads data models before reports, creates missing folders, then test-runs each report.
5. **Finish or roll back.** On success, posts release notes and records the deploy. On failure, restores the backup and explains why.

### The AI advises. Code acts.

The AI component holds **no platform credentials and has no deploy tool**. It returns a schema-validated review, and any finding that cannot be matched to the actual diff is dropped. Every deploy, backup and rollback is plain, predictable code. A wrong or manipulated AI answer cannot deploy anything, and cannot lower the risk below what the rules decided.

## Try it in two minutes, no Oracle needed

Demo mode replays recorded Oracle responses and cached AI output, so you can watch all three outcomes locally.

```bash
git clone https://github.com/Arbitra/elevion.git
cd elevion
make demo
```

Or open it in [GitHub Codespaces](https://codespaces.new/Arbitra/elevion) and run `make demo` there.

You will see three pull requests replayed:

1. **Add a column:** low risk, auto-deployed, report runs.
2. **Tighten a filter:** 312 suppliers disappear and a bank account column appears, so it waits for approval.
3. **Broken data model:** the post-deploy test run fails, so the backup is restored and the failure explained.

## Use it on your own Fusion instance

### 1. Lay out your content repo

Store objects **exploded** (unzipped), so pull requests show readable SQL diffs. Elevion packs them back into archives at deploy time.

```
your-bi-content/
  catalog/Custom/Finance/Payables/
    Supplier List DM.xdm/      # _datamodel.xdm, ~metadata.meta, ...
    Supplier List.xdo/         # _report.xdo, layouts
  elevion.yaml
  .github/workflows/elevion.yml
```

To start from what is already in Fusion:

```bash
elevion export --env dev --path "/Custom/Finance" --out ./catalog
```

### 2. Configure `elevion.yaml`

```yaml
platform: oracle-bip         # the adapter to use; more platforms on the roadmap

environments:
  test:
    url_secret: FUSION_TEST_URL
    user_secret: FUSION_TEST_USER
    password_secret: FUSION_TEST_PASSWORD
    allowed_roots: ["/Custom"]
  prod:
    url_secret: FUSION_PROD_URL
    user_secret: FUSION_PROD_USER
    password_secret: FUSION_PROD_PASSWORD
    allowed_roots: ["/Custom"]
    always_require_approval: true

sandbox_folder: "/Custom/Elevion/Sandbox"

risk:
  row_change_pct_high: 10
  row_change_abs_high: 100
  sensitive_columns:
    - BANK_ACCOUNT_NUM
    - SALARY
    - NATIONAL_IDENTIFIER
    - TAX_REGISTRATION_NUM

llm:
  provider: anthropic        # or openai, or any OpenAI-compatible gateway
  api_key_secret: LLM_API_KEY

approvals:
  provider: github-environments   # or slack
```

### 3. Add the GitHub Action

```yaml
# .github/workflows/elevion.yml
name: Elevion
on:
  pull_request:
    paths: ["catalog/**"]

permissions:
  contents: read
  pull-requests: write

concurrency:
  group: elevion-test
  cancel-in-progress: false

jobs:
  review-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: Arbitra/elevion@v1
        with:
          target-env: test
        env:
          FUSION_TEST_URL: ${{ secrets.FUSION_TEST_URL }}
          FUSION_TEST_USER: ${{ secrets.FUSION_TEST_USER }}
          FUSION_TEST_PASSWORD: ${{ secrets.FUSION_TEST_PASSWORD }}
          LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
```

Credentials stay in your secret store. Elevion never prints them and masks them in every log.

### CLI reference

```bash
elevion review   --env test                 # review the current branch against TEST; changes nothing
elevion deploy   --env test                 # deploy after review, with backup and test-run
elevion deploy   --env prod --approved-by CAB-1234
elevion rollback --env test --run-id <id>   # restore a previous run's backups
elevion runs     --env prod                 # deploy history
```

## What every run leaves behind

- **One PR comment** a reviewer can act on in under a minute: risk, findings with line numbers, a before/after table, release notes.
- **Backups** of every object that was overwritten.
- **A run record**: commit, author, approver, risk, results, rollback if any.
- **An audit log** committed to Git, one line per deployed object.

## Project status

Built during a 36-hour hackathon. Working today, for Oracle Fusion BI Publisher:

- [x] Change detection and catalog path mapping
- [x] SQL rules: sensitive columns, filters, hard-coded IDs
- [x] Sandbox old-vs-new run and row comparison
- [x] AI explanation with citation checking
- [x] Risk scoring and approvals
- [x] Backup, deploy, test-run, automatic rollback

## Future scope: beyond Oracle

Oracle BI Publisher is the first platform, not the only one. The same gap exists wherever business teams build reports, workflows and configuration in a browser and move them to production by hand, or with tools that copy changes without reviewing them.

Elevion's core does not depend on Oracle. Detection, review, risk scoring, approvals, backup, rollback and the run record are platform-neutral. Each platform plugs in through one small **adapter** with six operations:

```python
class PlatformAdapter(Protocol):
    def exists(self, path: str) -> bool: ...
    def download(self, path: str) -> bytes: ...
    def upload(self, path: str, content: bytes) -> None: ...
    def run(self, path: str, params: dict) -> RunResult: ...   # execute old vs new for the data diff
    def backup(self, path: str) -> Backup: ...
    def restore(self, backup: Backup) -> None: ...
```

Each adapter also brings its own rules, such as the right SQL dialect, or the right list of sensitive fields for that platform.

### Platforms on the roadmap

| Platform | What Elevion would review and release | Why it needs Elevion |
|---|---|---|
| **Oracle Fusion OTBI** | Analyses and dashboards | Same catalog, same manual moves as BI Publisher |
| **Oracle EBS** | BI Publisher reports, concurrent programs | Long-lived on-premise estates with hand-run migrations |
| **SAP** | BusinessObjects reports and universes, SAP Analytics Cloud stories, BW queries | Promotion and transport tools move content but don't explain what changes in the data |
| **Salesforce** | Reports, dashboards, Flows, validation rules, permission sets | Many orgs still promote with change sets; a Flow or sharing change can quietly alter who sees what |
| **Workday** | Custom reports, calculated fields, business process configuration | Configuration is tenant-to-tenant and largely manual, with no Git history |
| **ServiceNow** | Update sets, reports, ACLs | Update sets move changes in bulk with little review of their effect |
| **Power BI and Tableau** | Datasets, semantic models, workbooks | A changed measure or filter shifts every number downstream |
| **NetSuite** | Saved searches, SuiteScripts, workflows | Saved searches drive reporting and integrations, often edited directly in production |

### What else is planned

- [ ] **Drift detection.** Find objects edited directly in an environment, and open a PR so Git catches up.
- [ ] **Scheduled drift reports** across all environments and clients.
- [ ] **Cross-platform release history.** One dashboard for every release, whatever the system.
- [ ] **Policy packs per industry.** Sensitive-field lists and risk thresholds for finance, HR and healthcare data.

If your team lives on one of these platforms and moves changes by hand, we'd like to hear from you. Open an issue describing how you release today.

## Contributing

Issues and PRs are welcome, especially from people who live in Oracle Fusion, SAP, Salesforce or Workday every day. Good places to start:

- New SQL rules (see `packages/core/elevion_core/rules/`)
- Sensitive-column lists for other Fusion modules (HCM, Procurement, Projects)
- A platform adapter for a system on the roadmap

See [CONTRIBUTING.md](CONTRIBUTING.md). Look for issues labelled [`good first issue`](https://github.com/Arbitra/elevion/labels/good%20first%20issue).

## License

[Apache-2.0](LICENSE)

---

<div align="center">

**If Elevion saves you a download-upload-and-hope deploy, a ⭐ helps other teams find it.**

Built by Team Arbitra at Calfus · #hackathonep26h2

</div>

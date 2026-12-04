<div align="center">

<img src="docs/assets/social-preview.png" alt="Elevion: an AI release agent for enterprise configuration changes" width="760">

# Elevion

**AI-assisted review and safe deploys for enterprise configuration and reporting changes.**

Treat configuration like code: pull requests, plain-English review, risk scoring, backups and automatic rollback.

<!-- Add a GIF of the PR comment appearing here once the demo is recorded: docs/assets/demo.gif -->

</div>

---

## The idea

Many enterprise platforms let business teams build reports, workflows and configuration through a browser, but offer no Git-based review before a change reaches production. People move changes between environments by hand, or with tools that copy files without explaining what actually changed.

Elevion sits on top of a change like a pull request review:

- **Reads the change** and checks it against a set of rules.
- **Runs the old and new versions side by side** and compares the results.
- **Explains the difference in plain English**, citing the specific thing that changed.
- **Scores the risk**: low-risk changes can deploy automatically; risky ones wait for a person to approve.
- **Backs up before deploying**, verifies the change after deploy, and **restores automatically** if something breaks.

### The AI advises. Code acts.

The AI component holds no credentials and has no deploy tool. It returns a review, and any finding that can't be tied back to the actual change is dropped. Every deploy, backup and rollback is plain, predictable code — a wrong or manipulated AI answer can't deploy anything, and can't lower the risk below what the rules decided.

## Project status

Built during a 36-hour hackathon. Working end-to-end for one enterprise platform today; more details, setup instructions and a public demo are coming as the project matures.

## Contributing

Issues and PRs are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache-2.0](LICENSE)

---

<div align="center">

Built by Team Arbitra at Calfus · #hackathonep26h2

</div>

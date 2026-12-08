<!-- owner: Automata | zone: technical | purpose: index of the enhancements/SEP process documentation -->
# Enhancements Wiki

Cross-organization enhancement tracking for Shikanime Labs and Shikanime Studio.

## Canonical Documentation

- [SEP process](https://github.com/shikanime-labs/enhancements/blob/main/README.md) — what qualifies as an enhancement, the issue-plus-SEP workflow, and the stage progression provisional → implementable → implemented.
- [SEP directory](https://github.com/shikanime-labs/enhancements/tree/main/seps) — all Shikanime Enhancement Proposals, filed under `seps/<owning-org>/NNNN-short-title/`, each with a `sep.yaml` (number, owning org, status) and a `README.md` body.
- [SEP template](https://github.com/shikanime-labs/enhancements/tree/main/seps/NNNN-sep-template) — copy this directory when the tracking issue is filed.
- [Enhancement issue template](https://github.com/shikanime-labs/enhancements/blob/main/.github/ISSUE_TEMPLATE/enhancement.md) — the tracking-issue form; its issue number becomes the SEP number.

## Proposals

- [SEP-7 — Label taxonomy and reset automation](https://github.com/shikanime-labs/enhancements/blob/main/seps/shikanime-labs/7-label-taxonomy/README.md) — one label convention for both orgs plus a workflow that keeps repositories converged to it; `provisional`, owned by shikanime-labs, tracked in issue #7.
- [SEP-15 — In-repo docs as the agent workflow knowledge base](https://github.com/shikanime-labs/enhancements/blob/main/seps/shikanime-labs/15-docs-as-agent-knowledge-base/README.md) — makes in-repo `docs/` the canonical home for agent-facing workflow knowledge, with the GitHub wiki kept as a rendered human index that links to it; `implemented`, owned by shikanime-labs, tracked in issue #15.

## Contribution

Blank issues are disabled. Open enhancement tracking issues through the
[enhancement issue template](https://github.com/shikanime-labs/enhancements/blob/main/.github/ISSUE_TEMPLATE/enhancement.md);
usage questions go to
[shikanime-labs/manifests Discussions](https://github.com/shikanime-labs/manifests/discussions)
before an issue is opened.

## Navigation

- [Tracking issues](https://github.com/shikanime-labs/enhancements/issues) — one umbrella issue per enhancement. Its number is the SEP number.

This wiki stays minimal by design: the process and the proposals are canonical in-repo where they get PR review. Developer notes that outgrow that rule land here.

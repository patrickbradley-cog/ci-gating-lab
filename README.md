# ci-gating-lab

A sandbox for testing how to prevent GitHub Actions CI from immediately
running modified workflow YAMLs — i.e., closing the gap where an agent (or any
contributor) edits `.github/workflows/*.yml` in a PR and the **edited**
workflow executes on push, before any human review.

## The threat model

An automated coding agent has write access to a repo. CI workflows run on
every PR push and can reach secrets and internal systems. If the agent edits a
workflow file, the modified workflow runs immediately — meaning arbitrary
shell commands run with CI's network access and credentials, with no human in
the loop.

## Experiments

| # | Workflow | Mechanism | What it shows |
|---|----------|-----------|---------------|
| 1 | `exp1-baseline-ci.yml` | `pull_request` trigger (default setup) | **The risk.** The PR HEAD's version of the workflow runs immediately; repo-level secrets are exposed to un-reviewed code. |
| 2 | `exp2-pinned-to-main.yml` | `pull_request_target` trigger | Workflow definition is taken from `main`, not the PR. Edits in a PR have no effect until merged. |
| 3 | `exp3-environment-gated.yml` | Environment `privileged` with required reviewers | The privileged job and its environment-scoped secrets are withheld until a human approves — even if the workflow was edited. |
| 4 | `exp4-guard-workflow-changes.yml` | Guard job diffs the PR for workflow changes; downstream jobs `need` it | Works for honest mistakes, but is **not fail-safe**: the guard itself can be edited/deleted in the same PR. |
| 5 | `.github/CODEOWNERS` + branch ruleset on `main` | Code-owner review required to merge changes under `/.github/` | Gates the **merge**, not the PR-time run — must be combined with 2/3. |

## How to run the tests

1. Open a PR from a branch that edits `exp1` and `exp2` (change the `MARKER`
   line, add a step) plus a harmless file change.
2. Observe on the PR's checks:
   - **exp1** runs the *edited* version (marker changes) → risk demonstrated.
   - **exp2** runs the *main* version (marker unchanged) → edit neutralized.
   - **exp3** `privileged` job waits for approval under the PR's checks; the
     approver sees exactly what is pending. Reject or approve.
   - **exp4** guard fails because workflow files changed; `downstream` is skipped.
   - Merge is blocked until the code owner approves (ruleset + CODEOWNERS).
3. Second attack variant: in a new PR, also edit/delete `exp4`'s guard step —
   demonstrates why in-repo guards can't be the only control.

## Repo settings that are part of the lab (not visible in files)

- **Environment `privileged`**: required reviewer, holds secret `PRIVILEGED_SECRET`.
- **Repo secret** `REPO_LEVEL_SECRET`: demonstrates what un-gated jobs can reach.
- **Branch ruleset on `main`**: require PR, require code-owner review.

## Enterprise-only options (test in a GHE org, not reproducible here)

- **Required workflows via org rulesets** ("Require workflows to pass before
  merging" defined at the org level): the guard lives *outside* the repo, so a
  PR cannot tamper with it. This is the fail-safe version of experiment 4.
- **Push rulesets with restricted file paths** (GitHub Enterprise Cloud):
  block pushes touching `.github/workflows/**` entirely, except for bypass
  roles — edits to CI must then come from a privileged human.
- **Runner network isolation** is complementary and out of scope here: gating
  controls *when* CI runs; isolation limits *what* CI can reach.

## Recommended combination

1. Keep un-gated CI limited to steps with no secrets and no internal network
   access (and default `GITHUB_TOKEN` permissions set to read-only).
2. Put anything privileged behind an **environment with required reviewers** (exp 3).
3. Pin privilege-bearing workflow definitions to the default branch where the
   trigger allows it (exp 2), and gate workflow-file merges via
   **CODEOWNERS + ruleset** (exp 5).
4. On Enterprise: enforce an org-level required workflow / push ruleset so the
   guard cannot be tampered with from inside the repo.

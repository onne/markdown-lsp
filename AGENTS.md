# AGENTS.md

## Overview
This file tracks the status of the goal to rebase the path-traversal security hardening branch (`origin/fix/path-traversal` / local `main` at `768d30f`) interactively and incrementally over the fork base (`upstream/main` at `88ee065`), while keeping the hardening intact and proposing a PR to the fork base.

## Core Objective
- Perform interactive, incremental rebase of hardening commit `768d30f` on top of `upstream/main` - **COMPLETE**.
- Analyze upstream commits against strict security scrutiny - **COMPLETE**.
- Grill the user on changes (high level) and security evaluations - **COMPLETE**.
- Preserve the hardening (prevent deletion of the `hooks/` directory and `hooks.json` which were removed in upstream) - **COMPLETE**.
- Deliver a PR proposing the hardening to `upstream/main` - **POSTPONED** (branch pushed to fork, PR on hold per user request).

## Current Git State
- **HEAD**: `4029633` (security: pin reusable dependabot auto-merge workflow to secure SHA)
- **Local Branch**: `fix/path-traversal-rebased`
- **Remote Branch**: `origin/fix/path-traversal-rebased` (pushed to user fork `onne/markdown-lsp`)
- **Upstream Base**: `upstream/main` at `88ee065`

## Upstream Commits Reviewed & Audited
1. `1eb7124` refactor: remove hooks.json
   - *Scrutiny*: Safe but removes our hooks entry point.
   - *Action*: Rejected removal; restored `hooks/hooks.json` to preserve local integrations.
2. `c76aaab` refactor: remove hooks directory
   - *Scrutiny*: Safe but removes hook validation scripts.
   - *Action*: Rejected removal; restored and significantly hardened hook validation scripts.
3. `bf47f34` ci: add dependabot auto-merge workflow
   - *Scrutiny*: HIGH RISK. Uses a mutable `@main` ref on a reusable workflow (`zircote/.github/.github/workflows/reusable-dependabot-automerge.yml@main`), exposing the repo to downstream supply-chain attacks if `@main` is compromised.
   - *Action*: Hardened and pinned the reusable workflow to secure commit SHA `5a805176eb4f3f22cba7bb0a25d46dc7306872e3`.
4. `26ad5b2` chore: add Dependabot configuration
   - *Scrutiny*: Safe.
5. `8a3656b` chore: bump actions/checkout from 4 to 6
   - *Scrutiny*: Safe.
6. `5f4fa4d` chore: bump actions/setup-node from 4 to 6
   - *Scrutiny*: Safe.
7. `88ee065` chore(deps): bump actions/checkout from 6 to 7
   - *Scrutiny*: Safe.

## Detailed Plan & Execution
1. **Analyze Upstream Commits**: Evaluated security of all 7 upstream commits. Detected mutable workflow tag vulnerability in Dependabot auto-merge workflow.
2. **Review with User**: Presented findings and agreed to restore hooks and secure the reusable workflow.
3. **Resolve Conflicts & Keep Hardening Intact**:
   - Rebased path traversal hardening on top of `upstream/main`.
   - Prevented removal of `hooks/` folder and `hooks/hooks.json`.
4. **Harden Path Validation Checks**:
   - Fixed directory sibling prefix bypass vulnerability (partial prefix match traversal) in all 4 hook scripts using a trailing-path-separator verification.
5. **CI Security Scrutiny & Hardening**:
   - Audited `.github/workflows/ci.yml` and detected a supply chain risk: curl-downloading and executing unverified, pre-compiled `latest` binary of `marksman` with `sudo` permissions.
   - Mitigated this supply chain vulnerability by configuring the pipeline to set up the official `.NET 9 SDK` (`actions/setup-dotnet@v4`) and compiling `marksman` from source directly using its official release tag `2026-01-28`.
6. **Branch Push**:
   - Branch pushed to user's fork `onne/markdown-lsp`.
   - PR URL available for the user to open the PR with a single click (currently on hold).

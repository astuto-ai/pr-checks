# pr-checks

Shared pull request checks for astuto-ai repositories. This repo is public because GitHub lets a public repository call shared workflows only from a public one.

- `.github/workflows/pr-jira-check.yml`: the branch name must hold a valid Jira ticket.
- `.github/workflows/security-pr.yml`: secrets, code, dependency and malicious-content checks on what the PR changes.

Never commit secrets, internal notes or account IDs here.

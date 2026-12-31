# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Latest GitHub Updates

### GitHub CLI sign-ins now use expiring tokens

Starting with GitHub CLI 2.108, new browser-based `gh auth login` sign-ins request short-lived tokens by default. Existing credentials don't change automatically.

- To switch, run `gh auth logout`, then `gh auth login`.
- For Git over HTTPS, run `gh auth setup-git`.
- In scripts, call `gh auth token` when needed instead of saving a copy.

Source: GitHub Changelog, December 16, 2026: [Expiring tokens by default](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/)

### Secure a public repository with gh secure

This free GitHub CLI extension from GitHub Security Lab helps repository admins turn on branch protection, private vulnerability reporting, secret scanning, Dependabot, and CodeQL.

- Install it with `gh extension install GitHubSecurityLab/gh-secure`.
- Preview changes with `gh secure --dry-run` before applying them.

Source: GitHub Blog, December 8, 2026: [Secure your repository in two minutes](https://github.blog/security/secure-your-repository-in-two-minutes-gh-secure/)

### Build your first Copilot skill

A skill is a folder with a `SKILL.md` file that tells Copilot when and how to do a task. Start small, then improve it with your team through pull requests.

Source: GitHub Blog, December 21, 2026: [Copilot skills GitHub employees use every day](https://github.blog/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/)

### Retry checks from the new pull request Overview

In the public preview, you can rerun eligible failed Actions jobs from the Overview page if you have write access. You can also dismiss reviews there if you have permission.

Source: GitHub Changelog, December 17, 2026: [Pull request Overview improvements](https://github.blog/changelog/2026-12-17-pull-request-overview-page-improvements-public-preview/)

### Check your Copilot model choices

Kimi K3 and MAI-Code-1.1-Flash were retired on December 18. The suggested alternatives are Kimi K3.1 Pro and MAI Code 2 Flash. Update any workflows that name the old models.

Source: GitHub Changelog, December 18, 2026: [Copilot model deprecations](https://github.blog/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/)

### Learn from Awesome Copilot workflows

These examples are useful starting points for learning agentic workflows. Review triggers, permissions, and outputs before adopting one.

- [Daily Issues Report](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md): summarizes issue activity on weekdays.
- [Relevance Check](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md): comments on whether an issue or pull request is still relevant.
- [Stale Repository Report](https://github.com/github/awesome-copilot/blob/main/workflows/ospo-stale-repos.md): finds inactive repositories and recommends archival.

Source: Awesome Copilot workflows, reviewed December 31, 2026: [Workflow collection](https://awesome-copilot.github.com/workflows/)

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

### Secure a public repository with gh secure

This free GitHub CLI extension checks a public repository's core security settings and helps enable what's missing. You need admin access.

- Install it with `gh extension install GitHubSecurityLab/gh-secure`.
- Preview changes first with `gh secure --dry-run`.

*Source: [GitHub Blog](https://github.blog/security/secure-your-repository-in-two-minutes-gh-secure/) · December 8, 2026*

### Build your first Copilot skill

A skill is a folder with a SKILL.md file that tells Copilot when and how to do a task. Start small: automate the setup and keep the judgment calls for yourself.

*Source: [GitHub Blog](https://github.blog/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/) · December 21, 2026*

### Take your Copilot customizations to the cloud

Add a .copilot directory to your dotfiles repository and enable sync in Copilot in the cloud settings. Your personal skills, custom agents, and instructions then follow you across cloud sessions.

*Source: [GitHub Changelog](https://github.blog/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/) · December 17, 2026*

### Rerun failed checks from the pull request Overview

The new Overview page, in public preview, lets you rerun eligible failed Actions jobs if you have write access. With permission, you can also dismiss reviews there.

*Source: [GitHub Changelog](https://github.blog/changelog/2026-12-17-pull-request-overview-page-improvements-public-preview/) · December 17, 2026*

### GitHub CLI sign-ins now use expiring tokens

Starting with GitHub CLI 2.108, new browser sign-ins request short-lived tokens by default. Existing credentials don't change.

- Run `gh auth logout`, then `gh auth login`, to switch.
- If you use Git over HTTPS, also run `gh auth setup-git`.

*Source: [GitHub Changelog](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/) · December 16, 2026*

### Check your Copilot model choices

Kimi K3 and MAI-Code-1.1-Flash were deprecated on December 18. Suggested alternatives are Kimi K3.1 Pro and MAI Code 2 Flash.

*Source: [GitHub Changelog](https://github.blog/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/) · December 18, 2026*

### Get ready for Git 3.0

Git 2.98 speeds up pushes into large repositories. Git 3.0 is approaching with new defaults, including SHA-256 and reftable for new repositories, so test your tooling now.

*Source: [GitHub Blog](https://github.blog/open-source/git/highlights-from-git-2-98/) · December 21, 2026*

## Agentic workflows to learn from

Example workflows from Awesome Copilot. Review their triggers, permissions, and outputs before adopting one.

- [Daily Issues Report](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md): a weekday summary of issue activity. A good first read.
- [Relevance Check](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md): a slash command that comments on whether an issue or pull request still matters.
- [Stale Repository Report](https://github.com/github/awesome-copilot/blob/main/workflows/ospo-stale-repos.md): a monthly report of inactive repositories in an organization.

*Source: [Awesome Copilot workflows](https://awesome-copilot.github.com/workflows/)*

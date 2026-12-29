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

`gh secure` is a free GitHub CLI extension from the GitHub Security Lab that checks core security settings and helps turn on what is missing.

- Covers branch protection, private vulnerability reporting, secret scanning with push protection, Dependabot, and CodeQL code scanning.
- Needs admin access. Preview with `gh secure --dry-run` before applying changes.

Source: [GitHub Blog, December 8, 2026](https://github.blog/security/secure-your-repository-in-two-minutes-gh-secure/)

### GitHub Apps can trust Actions workflows

A trusted workflow can now use its OpenID Connect token to authenticate as a GitHub App, so you no longer need to store the app's private key. This is in public preview.

- Set a federation policy on the app, grant `id-token: write`, and use `actions/create-github-app-token` v3.5.0 or later.

Source: [GitHub Changelog, December 18, 2026](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)

### Take your Copilot customizations to the cloud

Copilot in the cloud can read personal skills, custom agents, and instructions from a `.copilot` directory in your dotfiles repository.

- Select the repository and enable syncing in your Copilot in the cloud settings.

Source: [GitHub Changelog, December 17, 2026](https://github.blog/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/)

### GitHub CLI now defaults to expiring tokens

Starting with GitHub CLI 2.108, new browser sign-ins request short-lived tokens that the CLI refreshes automatically.

- Existing sign-ins don't change: run `gh auth logout`, then `gh auth login`.
- For Git over HTTPS, run `gh auth setup-git`.

Source: [GitHub Changelog, December 16, 2026](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/)

### Check your workflows that handle fork pull requests

Since December 2, GitHub Actions blocks the pull-request-target trigger by default in affected public repositories.

- Check Policy insights for blocked runs, and prefer the safer pull-request event where it fits.

Source: [GitHub Changelog, December 2, 2026](https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)

### Test your Copilot skills with evals

An agent skill is a folder with a `SKILL.md` file that teaches Copilot a recurring task. Evals check that it does the whole job across different inputs and models.

- Define what a good result looks like, run the eval, then fix what fails.

Source: [GitHub Blog, December 16, 2026](https://github.blog/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/)

### Prepare your tools for Git 3.0

Git 2.98 speeds up pushes into large repositories, and Git 3.0 is approaching with breaking changes such as SHA-256 by default for new repositories.

- If your tooling assumes SHA-1 or reads refs directly from disk, start testing now.

Source: [GitHub Blog, December 21, 2026](https://github.blog/open-source/git/highlights-from-git-2-98/)

### Borrow an agentic workflow from Awesome Copilot

The Awesome Copilot collection includes ready-made workflow examples to study and adapt.

- [Daily Issues Report](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md) summarizes issue activity on weekdays.
- [Relevance Check](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md) assesses whether an issue or pull request still matters, on request.
- Review triggers, permissions, and safe outputs before using one.

Source: [Awesome Copilot workflows, reviewed December 29, 2026](https://awesome-copilot.github.com/workflows/)

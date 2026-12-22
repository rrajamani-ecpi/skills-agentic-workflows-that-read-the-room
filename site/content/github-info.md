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

## Agentic workflow ideas

### Start small with a daily issues report

A short example workflow that summarizes new, closed, and stale issues on weekdays. It reads repository data and publishes the report as a GitHub issue.

Source: [Awesome Copilot workflows](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md), reviewed December 22, 2026

### Check whether an old issue still matters

A maintainer types `/relevance-check` on an issue or pull request, and the agent comments with evidence and a recommendation. A person still decides what to close.

Source: [Awesome Copilot workflows](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md), reviewed December 22, 2026

### Keep comments and READMEs in step with code

A weekly workflow that looks for stale comments and README snippets, then opens a draft pull request with text-only fixes for review.

Source: [Awesome Copilot workflows](https://github.com/github/awesome-copilot/blob/main/workflows/weekly-comment-sync.md), reviewed December 22, 2026

### Find inactive repositories

A monthly report that lists repositories with no recent activity (365 days by default) so an organization can decide what to archive.

Source: [Awesome Copilot workflows](https://github.com/github/awesome-copilot/blob/main/workflows/ospo-stale-repos.md), reviewed December 22, 2026

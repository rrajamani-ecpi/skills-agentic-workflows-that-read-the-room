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

## Agentic workflows to try

### Check whether an issue is still relevant

A `/relevance-check` command asks Copilot to review an issue or pull request and post one comment recommending what to do next.

- Useful for backlog triage, while maintainers keep the final decision.

Source: [Awesome Copilot workflows, Relevance Check](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md), reviewed January 1, 2027

### Keep comments and READMEs in sync

Weekly Comment Sync looks for text that contradicts the code and opens a draft pull request when changes are needed.

- It is instructed to edit documentation and comments, not executable logic.

Source: [Awesome Copilot workflows, Weekly Comment Sync](https://github.com/github/awesome-copilot/blob/main/workflows/weekly-comment-sync.md), reviewed January 1, 2027

### Start with a daily issues report

A short workflow example that creates a weekday summary of new, closed, and stale issues.

- A compact file to read when learning triggers, permissions, and safe outputs.

Source: [Awesome Copilot workflows, Daily Issues Report](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md), reviewed January 1, 2027

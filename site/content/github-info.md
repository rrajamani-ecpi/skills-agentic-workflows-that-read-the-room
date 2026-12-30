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

## Agentic workflow examples to learn from

Source: [Awesome Copilot workflows](https://awesome-copilot.github.com/workflows/), reviewed through the definitions in the [`github/awesome-copilot` repository](https://github.com/github/awesome-copilot/tree/main/workflows) on December 30, 2026.

- **[Daily Issues Report](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md):** A short starter example that runs on weekdays and creates an issue summarizing new, closed, and stale issues. Start here to learn the basic structure.
- **[Relevance Check](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md):** A `/relevance-check` command for maintainers that reviews an issue or pull request and comments on whether it is still relevant.
- **[Stale Repository Report](https://github.com/github/awesome-copilot/blob/main/workflows/ospo-stale-repos.md):** A monthly or manually run audit that reports inactive repositories in an organization and recommends candidates for archiving.

**Learning tip:** Before adopting a workflow, check its triggers, `permissions`, `tools`, and `safe-outputs` to see when it runs, what it can access, and what it can change.

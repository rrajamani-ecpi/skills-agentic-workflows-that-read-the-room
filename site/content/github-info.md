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

### Triage with a slash command

*Source: [Awesome Copilot, Relevance Check workflow](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md), reviewed December 2026*

Maintainers can type `/relevance-check` on an issue or pull request to get one comment on whether it is still worth keeping open.

- The assessment cites evidence and recommends keeping it open, considering closure, or asking a maintainer.
- A companion [Relevance Summary workflow](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-summary.md) collects the results for open items into one issue.

### Start small with a daily issues report

*Source: [Awesome Copilot, Daily Issues Report workflow](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md), reviewed December 2026*

This short example is a useful first read for learning agentic workflows: it runs on weekdays and files a summary as a GitHub issue.

- It covers new, closed, and stale issues.
- Repository permissions are read-only, with issue creation declared under safe outputs.

### Find stale repositories

*Source: [Awesome Copilot, OSPO Stale Repository Report workflow](https://github.com/github/awesome-copilot/blob/main/workflows/ospo-stale-repos.md), reviewed December 2026*

This monthly workflow reports inactive repositories in an organization and recommends candidates for archiving.

- The default inactivity threshold is 365 days, and specific repositories or topics can be exempted.

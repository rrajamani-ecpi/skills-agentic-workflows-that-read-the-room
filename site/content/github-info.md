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

### Start small with a daily issue report

The Daily Issues Report example runs on weekdays and posts a summary of open issues as a new GitHub issue. It's a short, readable first agentic workflow to study.

- Covers new, resolved, and stale issues.
- Reads the repository and issues, with issue creation declared as a safe output.

*Source: [Awesome Copilot workflows](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md), reviewed December 2026*

### Check whether old issues still matter

The Relevance Check example adds a `/relevance-check` command for issues and pull requests. It compares the request with the current codebase and replies with evidence and a recommendation.

- Limited to users with admin, maintainer, or write roles.
- Posts at most one comment, leaving the decision to people.

*Source: [Awesome Copilot workflows](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md), reviewed December 2026*

### Find inactive repositories

The OSPO Stale Repository Report example runs monthly or on demand and lists repositories that may be candidates for archiving.

- The default inactivity threshold is 365 days.
- You can exempt repositories by name or topic.

*Source: [Awesome Copilot workflows](https://github.com/github/awesome-copilot/blob/main/workflows/ospo-stale-repos.md), reviewed December 2026*

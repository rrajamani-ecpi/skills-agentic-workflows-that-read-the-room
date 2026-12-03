---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

## Sources to review

Use these official sources for content updates:
- Repository notes: `notes/mona-notes.md`
- GitHub Blog latest posts: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

## Task

1. Review Mona's notes in `notes/mona-notes.md` to understand priorities and style guidelines.
2. Fetch and review content from GitHub Blog (latest), GitHub Changelog, and Awesome Copilot workflows.
3. Update `site/content/github-info.md` with concise, practical updates that readers will find valuable.
4. Include source context when content comes from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows.
5. Create a pull request for Mona to review with these updates.

## Important constraints

- Do not write directly to `main` branch.
- Use `safe-outputs` with `create-pull-request` to propose changes for Mona's review.
- Use a pull request title that mentions Mona or GitHub Info.
- Use web-fetch to read external content from GitHub Blog, GitHub Changelog, and Awesome Copilot workflows.
- Use repository API tools instead of terminal commands or sandboxed commands.
- Ensure all external content is fetched from public URLs only.

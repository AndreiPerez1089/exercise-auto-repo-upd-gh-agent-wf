---
name: update-github-info
description: Refresh the GitHub Info website with recent official GitHub Blog and Changelog updates.
intent: Keep the GitHub Info website accurate and useful to developers with concise, sourced updates for Mona to review.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
strict: true
model: gpt-4.1
model-routing: false
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    allowed-files:
      - "site/content/github-info.md"
    if-no-changes: "warn"
---

# Update GitHub Info

Read `notes/mona-notes.md` and follow its editorial guidance.

Use the web-fetch tool to read:
- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Also read `site/content/github-info.md`. Identify recent, practical GitHub updates that fit Mona's editorial angle and are supported by one or both official sources.

Update only `site/content/github-info.md`. Keep summaries short and practical, preserve the existing structure when useful, avoid duplicating existing themes, and mention the GitHub Blog or GitHub Changelog source whenever a change comes from those sources. Do not invent facts or add unverified claims.

Open a pull request for Mona to review through the configured `create-pull-request` safe output. In the pull request title and body, clearly describe the content changes and include the source links used.

If there are no meaningful changes or the source evidence is insufficient, use `noop` with a brief reason and do not create a pull request.

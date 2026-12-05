---
name: update-github-info
description: Keep the GitHub Info page current with concise, practical updates from official GitHub sources.
intent: Help developers learn GitHub faster by keeping Mona's GitHub Info page current with concise, cited official updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
network:
  allowed:
    - defaults
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    draft: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Web-fetch each of these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Use only verifiable information from these sources. Select recent updates or workflows that are useful to developers and relevant to Mona's editorial angle. Keep summaries short and practical, preserve the page's existing structure, and cite the source with a direct link for each update. Do not copy source text verbatim or add unsupported claims.

If any source cannot be fetched, do not edit the page or open a pull request; use `report_incomplete` with a brief explanation. If there are no relevant new updates or workflows, or the page already reflects them, use `noop` with a brief reason.

When an update is warranted, edit only `site/content/github-info.md`. Open a ready-for-review pull request using the configured safe output, with a concise explanation and source links in its description, addressed to Mona for review. Never write directly to the default branch or merge the pull request.

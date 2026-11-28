# Health sync console

A single static page that starts the private `google-health-sync` workflow from a
phone or desktop browser, with an optional date range.

## Use

1. Open the Pages URL.
2. Paste a **fine-grained** GitHub token: repository `google-health-sync` only,
   permissions **Actions: read and write** plus **Contents: read**, short expiry.
3. Press **Save and check repo**. The page confirms the repo is private and lists
   which of the five Actions secrets are set.
4. Choose a direction, optionally dates, keep **Dry run** ticked for the first
   pass, then **Start sync**.

The token is stored in `localStorage` for convenience and sent only to
`api.github.com`. Nothing else is collected. This repository is public because
GitHub Pages on a free account only serves public repositories; it contains no
secrets, and the token is never committed or transmitted anywhere else.

## Security notes

- The page cannot read health data. It only asks GitHub to start a workflow and
  reads run status and secret *names*.
- Revoke the token at any time in GitHub settings; the page then stops working
  until a new one is pasted.
- Anyone who opens this page without a token sees an empty console.

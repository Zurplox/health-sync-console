# Health sync console

One page, one button: it starts the private `google-health-sync` workflow, which
copies the donor Google Health account into the recipient account.

Open: <https://zurplox.github.io/health-sync-console/>

## Flow

1. Password gate.
2. Paste a fine-grained GitHub token once (stored in this browser only):
   repository `google-health-sync`, permissions **Actions: read and write** and
   **Contents: read**.
3. Press **Sync now**. The page dispatches the workflow, follows the run, and
   links the log.

There is an optional date range behind *pick a date range* for backfilling an
older period; the default is the last seven days.

## What the gate is and is not

The password is checked in the browser, so it is a speed bump, not real access
control: the page is static and public. The actual protection is the GitHub
token, which only the owner has, and which limits what anyone can do to
dispatching a workflow and reading run status.

## When the button is disabled

If the two Google refresh tokens are missing from the repository secrets, the
page says so and keeps the button off, because the run would fail on line one.
They come from a one-time browser sign-in on the PC (see the main project
`SETUP-CHECKLIST.md`).

## Privacy

The page cannot read health data. It calls `api.github.com` only, with the
token as a header. No analytics, no third-party scripts, no fonts.

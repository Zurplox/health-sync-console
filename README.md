# Health sync console

One page, one button. It opens the private `google-health-sync` workflow, where
you press **Run workflow**; that job copies the donor Google Health account into
the recipient account.

Open: <https://zurplox.github.io/health-sync-console/>

## Flow

1. Password gate (remembered on this browser until you press *lock this browser*).
2. Press **Sync now**; GitHub opens in a new tab with the workflow page.
3. Press **Run workflow**. Leave the dates blank to continue from where the last
   run stopped, however long ago that was.

## No token, on purpose

The page holds no credential and talks to no API. It is only a link: the trigger
is dispatched by GitHub itself, using the session you are already signed in with.
That keeps the public page harmless and means there is nothing to paste or lose.

## The gate

The password is checked in the browser, so it is a speed bump, not access
control. The page is static and public, and it grants nothing: the workflow page
it opens still requires your GitHub account.

## Privacy

No analytics, no third-party scripts, no fonts, no network calls. The only
external links are to github.com.
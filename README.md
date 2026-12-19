# X timeline RSS

Publishes an RSS feed of an X home timeline (chronological,
Following) using RSSHub inside a scheduled GitHub Actions run.
The feed is a static file on GitHub Pages, refreshed hourly.

Feed URL (unguessable filename, keep it private):

    https://xluthor3.github.io/timeline-feed/b9be95df77568e676c03b43b.xml

## Setup (one time)

1. Log in to x.com in a desktop browser with the account whose
   timeline you want.
2. Press F12, then Application > Cookies > https://x.com, and
   copy the value of the `auth_token` cookie.
3. In this repo: Settings > Secrets and variables > Actions >
   New repository secret. Name: `TWITTER_AUTH_TOKEN`.
   Paste the cookie value. Never put it in a file or a chat.
4. Actions tab > "X timeline RSS" > Run workflow, to test now
   instead of waiting for the hourly run.
5. Subscribe your RSS reader to the feed URL above.

## Maintenance

- Feed goes stale or runs start failing: the token has expired
  or X is blocking the runner. Repeat steps 1-3 with a fresh
  `auth_token`.
- Scheduled runs on public repos are disabled after 60 days
  with no repo activity. Push any small change to re-enable.
- The token is effectively full access to the X account.
  Treat the secret and the feed URL as private.

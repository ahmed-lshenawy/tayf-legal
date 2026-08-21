# tayf-legal

Public legal pages for **Tayf · طيف** (`com.ahmedlshennawy.tayf`), served by
GitHub Pages. This repository is public because Google Play requires the privacy
policy and the account-deletion page to be reachable without signing in — the
app's own source stays private.

| Page | URL | Used by |
|---|---|---|
| `index.html` | `/` | the app's About screen |
| `privacy.html` | `/privacy.html` | Play Console → **Store listing → Privacy policy** |
| `delete-account.html` | `/delete-account.html` | Play Console → **Data safety → Account deletion URL** |

Each page is Arabic first with a complete English section below it, so one URL
serves both languages and Play's reviewer can read either.

## Editing

Plain HTML, one shared stylesheet in `assets/style.css`. No build step — push to
`main` and Pages redeploys within a minute.

When the app starts collecting something new, or stops:

1. Edit the page.
2. Change **both** date stamps on it (the Arabic `آخر تحديث` and the English
   `Last updated`) — they are the only claim about how current it is.
3. Keep `AppRelease.legalUpdated` in `apps/mobile` in step with it.

The content is written against what the app actually does, not from a template.
Do not add a clause for a thing the code does not do: a policy that over-declares
is as wrong as one that under-declares, and Play checks the declaration against
the binary.

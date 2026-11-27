# Getting started

## Your first minute

Without an account, Kuro starts with an empty list kept on this computer and offers two ways forward: sign in to a service, or find something to add.

![The welcome screen](https://raw.githubusercontent.com/Simdrom/kuro/develop/docs/screenshots/welcome.png)

## Choosing where your list lives

| Choice | What happens |
| --- | --- |
| **AniList** | Your list is read from your account. Every change you make is sent at once, and retried while you are offline. |
| **MyAnimeList** | The same, with your MyAnimeList account. |
| **On this computer** | Your list never leaves your computer: it is stored only in `%LOCALAPPDATA%\Kuro`. Search, rankings and details still come from a service. |

The service you use is your **primary service**: it provides lists, search, rankings and details. **Settings › Accounts** shows which one it is.

## Signing in

Open **Settings › Accounts** and press **Sign in**. Your browser opens the service's own page, where you approve Kuro. You never type your password into Kuro, and you can revoke its access at any time from the service's website.

Released builds come with the client IDs they need built in. If you build Kuro yourself, see [[Building from source]] for how to make your own.

Sign-in sessions are stored in the **Windows Credential Manager**, never in a file.

## Adding your first titles

- **Search** (Ctrl+F) covers the whole catalogue of your service.
- **Seasonal** shows what airs this season; **Ranking** shows the top titles.
- Every card has a button that adds the title to your list with one click.

## A quick tour of the window

| Part | What it does |
| --- | --- |
| Navigation | A sidebar, or a tab bar on top. A narrow window switches to one column with a bottom bar. |
| Your list | My Anime and My Manga, grouped by status, with a count on each chip. |
| Detail panel | A title opens beside the list, or full width with the expand button. |
| Ctrl+K | The command palette: jump to any title, tab or setting, or run an action. |

Next: [[Your lists]] · [[Keyboard and mouse]]

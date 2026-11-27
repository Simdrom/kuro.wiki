# Privacy and security

## In short

- No analytics, no ads, no telemetry.
- Your password is never typed into Kuro: every sign-in happens on the service's own page.
- Sign-in tokens are kept in the **Windows Credential Manager**, never on disk or in logs.
- Kuro talks only to the services you use, and to GitHub to ask whether a new version is out (which can be turned off).

## Who Kuro talks to

| Service | When | What for |
| --- | --- | --- |
| AniList / MyAnimeList | Always, for the service you use | Lists, search, details, rankings, friends |
| Google Calendar | Only if you sign in to Google | The calendar of episodes Kuro creates |
| Crunchyroll (www.crunchyroll.com) | Only if you connect Kioku | Reading your watch history |
| GitHub (api.github.com) | About once a day, unless turned off | Asking for Kuro's latest release |
| Image hosts | When showing covers | Only known hosts |

Netflix and Prime Video imports read a file on your computer; nothing is sent to them.

## How Kuro protects you

- **No unsafe code**: `unsafe` is forbidden in every crate, except the setup's Start menu and desktop shortcuts, which need COM.
- **Sign-in** listens on 127.0.0.1 only while it runs, and checks Host, Origin, state and a one-time nonce. MyAnimeList uses PKCE. Google sign-in uses a loopback address on a free port and asks only for the calendars Kuro creates.
- **Network**: HTTPS only, bounded response sizes; images only from known hosts and decoded within limits.
- **Links from other programs** must match a known form. Only web addresses are ever handed to the system. Links that change your list are off until you allow them.
- **Kioku** talks only to www.crunchyroll.com, follows no redirects and sends its own user agent. Its sign-in window only shows Crunchyroll's pages over HTTPS and keeps nothing on disk.
- **New versions**: only api.github.com is asked, with its own user agent and no redirects, and only Kuro's own release pages are opened. Nothing is downloaded on its own.
- **Dependencies**: `cargo deny` checks advisories, licences and sources on every change, and Dependabot proposes updates weekly.

## Built-in client IDs

Released builds include AniList, MyAnimeList and Google client IDs. They identify the app, not you, and no client secret is used for AniList or MyAnimeList, so a built-in ID is safe to ship. Google treats the secret of a desktop app as public.

## Reporting a vulnerability

Please do not open a public issue. Use [GitHub's private vulnerability reporting](https://github.com/Simdrom/kuro/security/advisories/new). Only the latest release gets security fixes. See [SECURITY.md](https://github.com/Simdrom/kuro/blob/develop/SECURITY.md) for what to include and what is in scope.

# FAQ and troubleshooting

## Questions

**Is Kuro free?** Yes, with no ads and no analytics.

**Is it official?** No. Kuro is an independent project, not affiliated with AniList, MyAnimeList, Crunchyroll, Netflix, Amazon or RocketScience IT.

**Where does the idea come from?** From **ManGo**, the anime and manga tracker for iOS made by RocketScience IT. Its design was the starting point for Kuro, rebuilt from scratch for Windows without any of its code or artwork.

**Does it work on macOS or Linux?** No. Kuro is made for Windows: notifications, the Credential Manager, the setup and `kuro://` links are Windows features.

**Do I need an account?** No. Kuro can keep your list on this computer. An account lets the list follow you to the website and other devices.

**Can I use AniList and MyAnimeList at once?** Your list lives in one place, your primary service, chosen in **Settings › Lists**. Friends can come from either service.

**Does Kuro download updates on its own?** Never. It tells you once that a new version is out, and **Download** opens the release page.

**Where is my data?** In `%LOCALAPPDATA%\Kuro`, and sign-in sessions in the Windows Credential Manager. See [[Installing and updating]].

## Problems

**Windows says the publisher is unknown.** The files are not signed. Check the download against `SHA256SUMS` from the same release, then choose *More info › Run anyway*.

**The setup refuses to go back to an older version.** A newer Kuro changed your lists in a way the older one cannot read. Your lists are untouched; stay on the newer version.

**The setup failed.** Read `%TEMP%\Kuro-Setup.log`: it says what the setup did and where it stopped.

**My changes did not reach AniList or MyAnimeList.** Changes wait in an outbox while you are offline and are sent when the connection comes back. Ctrl+R (or F5) reads the list again.

**Google Calendar stopped updating.** The session probably expired: **Settings › Widget & automation** shows **Reconnect**. After you sign in, the calendar catches up.

**Kioku stopped working with Crunchyroll.** Kioku uses Crunchyroll's website API, which can change at any time. Disconnect, connect again, and if it still fails, open an issue.

**A Netflix import counts episodes wrongly.** Netflix's file rarely gives episode numbers, so Kioku counts them in the order watched. Fix a title in the review with **Choose title**, or untick it.

**Japanese or Korean text shows as boxes.** Fixed in 0.4.0. Update Kuro.

**A `kuro://step` link does nothing.** Turn on **Allow links that change my list** in **Settings › Widget & automation**. Step links only touch titles already in your list, and never a finished one.

## Starting clean

To try Kuro without touching your profile, run it with `KURO_PROFILE_DIR` set to an empty folder.

To remove everything, uninstall and tick *Also delete my lists, settings and sessions*.

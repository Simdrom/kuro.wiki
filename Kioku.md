# Kioku

*Kioku* (記憶) is Japanese for memory. Kioku reads your history on streaming platforms and marks as watched the episodes you watched there, **after you review every change**. Open it from **Settings › Accounts** or the Ctrl+K palette.

![Kioku with Crunchyroll, Netflix and Prime Video](https://raw.githubusercontent.com/Simdrom/kuro/develop/docs/screenshots/kioku.png)

| Platform | How Kioku gets the history | Official? |
| --- | --- | --- |
| Crunchyroll | Signs in and reads it | No: uses the API of Crunchyroll's own website |
| Netflix | Imports the file Netflix lets you download | Yes |
| Prime Video | Imports a file saved by a community script | The file, yes; the script is not from Amazon |
| Disney+ | Planned as an import of the file Disney hands out | Not available yet |

## Crunchyroll

> **Unofficial integration.** Crunchyroll has no public API. Kioku uses the API of Crunchyroll's own website, which can change or stop working at any time, and using it this way may go against Crunchyroll's terms of use. Use it at your own risk. Kioku is not affiliated with or endorsed by Crunchyroll.

1. **Connect** opens Crunchyroll's own sign-in page in a private window of Kuro (WebView2). Your password is typed into Crunchyroll and never reaches Kuro. The session is exchanged once for a refresh token, the only thing kept, in the Windows Credential Manager.
2. **Sync history** reads the history (anime episodes and films only) and looks up each series on your primary service. Nothing is written yet.
3. **The review** lists each title with its change, its source and how sure the match is.
4. **Changes are written only after you confirm.**

Kioku appears as a device called "Kuro" in your Crunchyroll account. **Disconnect** forgets the session in Kuro; to end it on Crunchyroll as well, remove that device in your account settings.

## Netflix

On netflix.com, open **Account › Profiles › your profile › Viewing activity**, choose **Download all**, and import that file in Kioku. Nothing is sent to Netflix.

The file gives episode titles but almost never their numbers, so episodes are counted in the order they were watched, and the review says so.

## Prime Video

Prime Video offers no download of the history. Kioku imports the file saved by [Watch History Exporter for Amazon Prime Video](https://github.com/twocaretcat/watch-history-exporter-for-amazon-prime-video), a community script you run in the browser console on your Prime Video watch history page. It reads the page and makes no requests of its own (checked in November 2026), but read it before running it, and expect it to break if Amazon changes that page.

Its file gives episode numbers and ids, so nothing has to be counted. Some series appear only as "Season 1"; the review shows one of their episodes so you can choose the right title.

## The review

- Unsure matches, gaps in the history and paused or dropped titles are **not ticked**.
- Series that were not found (most of a Netflix history is not anime) are folded into one line and can be ignored.
- Any title, found or not, can be set with **Choose title**; Kioku remembers the choice for later imports.
- Title lookups are kept for 30 days, so importing again is quick.

## What Kioku never does

- Progress never moves back.
- Completed titles and rewatches are left alone.
- Imported items are remembered, so syncing the same history again changes nothing.
- Nothing is written without your confirmation.

## Kioku on its own

Under **Settings › Widget & automation**, Kioku can:

- read the Crunchyroll history once a day or week. A notification says how many changes wait for your review, and opens Kioku. Nothing is written.
- look in your **Downloads** folder, about once an hour, for a Netflix or Prime Video history saved in the last two weeks: files with "netflix", "prime" or "amazon" in their name that read as such a history. Nothing outside that folder is read, and a file you set aside is not offered again.

## Following a sync in a terminal

A sync shows its progress in the window: the pages of history read, then the titles looked up (about two seconds each on AniList, to respect its limits). Release builds have no console; a debug build can log counts (never titles or ids):

```powershell
$env:RUST_LOG = "kuro_app=info,kuro_api=info"; cargo run -p kuro
```

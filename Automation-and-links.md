# Automation and links

**Settings › Widget & automation** gathers everything Kuro does on its own.

![Widget & automation settings](https://raw.githubusercontent.com/Simdrom/kuro/develop/docs/screenshots/automation.png)

## Desktop widget

An always-on-top widget with:

- the next episodes to air, with a countdown;
- what you are watching and reading, with a **+1** button;
- your statistics.

Each part can be turned off. Left open, the widget opens again with Kuro.

## Automatic backup

Saves a copy of your list every **day or week** in a folder you choose, as `kuro-backup-<date>.json`, and deletes the oldest copies beyond the number you keep. Other files in the folder are never touched.

A copy restores with **Settings › Data & caches › Import…**.

## Sync

Kuro can read your list from your account again every few hours, so changes made on the website or another device show up on their own.

Your own changes are always sent at once. Offline, they wait in an outbox and are sent when the connection comes back.

## Calendar

An `.ics` file or a Google Calendar of its own, kept up to date. See [[My Calendar]].

## Notifications

- **Episodes**: a new episode, with its cover and your progress, and buttons to mark it or open the title.
- **Schedule changes**: a title you watch that was delayed or is on a break, said once.
- **Reminders**: a title you are watching or reading that has not moved for one, two or four weeks (not one only waiting for its next episode), with a button to mark the next episode. Several at once come as one notification.
- **Weekly summary**: on Monday, what airs that week and the episodes you have left to catch up.
- **New versions**: once per new release. See [[Installing and updating]].

## Kioku

Can read your Crunchyroll history, or look for a Netflix or Prime Video file in Downloads, on its own. Nothing is written without your review. See [[Kioku]].

## `kuro://` links

Links open titles, searches and tabs, and a few do things without bringing the window forward, so a desktop shortcut, a hotkey tool or a Stream Deck can use them.

| Link | Does |
| --- | --- |
| `kuro://step/anilist/anime/<id>?by=1` | Adds 1 to 10 episodes or chapters (a negative number removes them) |
| `kuro://binge/anilist/anime/<id>` | Opens the binge session |
| `kuro://random/anime` | Opens a random title |
| `kuro://refresh` | Reads the list from the account again |

**Step links change your list**, so they do nothing until **Allow links that change my list** is on. Then a title's menu offers **Copy a link that adds one** (key L).

Step links only touch titles already in your list, never move a finished title, and answer with a notification when the window is not in front.

Links from other programs must match one of the known forms; anything else is ignored.

## Coming from a phone app

Kuro started from ManGo, the iOS app by RocketScience IT. This is how its phone features carry over to the desktop.

| On a phone | In Kuro |
| --- | --- |
| Home screen widgets | Always-on-top desktop widget |
| Live Activity | Binge session mini window |
| Swipe actions | Drag a row, double-click, middle-click, context menu |
| Siri Shortcuts | Ctrl+K palette and `kuro://` links |
| Safari extension | `kuro://` links, bookmarklet, copied links |
| Watch app | Tray icon and Windows notifications |

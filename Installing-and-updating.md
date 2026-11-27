# Installing and updating

## Download

Download `kuro-<version>-windows-x64-setup.exe` from [Releases](https://github.com/Simdrom/kuro/releases/latest). Each release also has:

| File | What it is |
| --- | --- |
| `kuro-<version>-windows-x64-setup.exe` | The setup, with the program inside |
| `kuro-<version>-windows-x64.zip` | The same program without a setup, with its licences and the README |
| `SHA256SUMS` | The checksum of each file |

Kuro runs on 64-bit Windows and needs no Visual C++ runtime: it is built with the C runtime linked in.

The files are not signed, so Windows SmartScreen may say the publisher is unknown. To check a download, compare its checksum with `SHA256SUMS`:

```powershell
Get-FileHash .\kuro-0.6.0-windows-x64-setup.exe -Algorithm SHA256
```

## What the setup does

The setup installs for your user only, without administrator rights, into `%LOCALAPPDATA%\Programs\Kuro`. It looks at what is already installed and offers the one action that fits:

| Installed | Button | What it does |
| --- | --- | --- |
| None | **Install** | Installs, with a Start menu shortcut and, if you want, a desktop one |
| An older version | **Update to X** | Lists what is new since the installed version, closes Kuro and replaces it |
| The same version | **Reinstall** | Writes the program again, which repairs it |
| A newer version | **Go back to X** | Installs this older version if it can still read your lists; if a newer Kuro changed them, it says so and changes nothing |

In every case your lists, settings and sessions are kept. The new program is written next to the old one and checked before it replaces it.

When it updates, the setup shows what changed in every version between the installed one and its own, in your language.

## Where things live

| What | Where |
| --- | --- |
| The program | `%LOCALAPPDATA%\Programs\Kuro` |
| Lists, settings and cache | `%LOCALAPPDATA%\Kuro` |
| Sign-in sessions | Windows Credential Manager |
| The setup's log | `%TEMP%\Kuro-Setup.log` |

## Uninstalling

**Uninstall…**, in the setup or in Windows **Settings › Apps**, closes Kuro and removes the program, its shortcuts and its entries. Your lists, settings and sessions stay unless you tick *Also delete my lists, settings and sessions*.

## Silent mode, for scripts

| Switch | Effect |
| --- | --- |
| `/S` | Silent: no window |
| `/uninstall` | Uninstalls |
| `/purge` | With `/uninstall`, also deletes lists, settings and sessions |
| `/desktop=yes` or `/desktop=no` | Whether to make a desktop shortcut |
| `/downgrade` | Lets a silent setup go back to an older version (it refuses otherwise) |

Silent mode ends with exit code 1 when it refused or failed. Details go to `%TEMP%\Kuro-Setup.log`.

## New versions

About once a day Kuro asks GitHub whether a newer release is out. A new one is announced once with a notification and then waits in the sidebar (**New version**) and in **Settings › About**, with **Download** (which opens the release page) and **Skip this version**. Nothing is downloaded on its own and nothing about you or your list is sent. **Check for new versions**, in the same place, turns it off.

![Settings › About with a new version available](https://raw.githubusercontent.com/Simdrom/kuro/develop/docs/screenshots/update.png)

<p align="center"><img src="logo.png" width="128" alt="ArchFiend AQW Client"></p>

# ArchFiend AQW Client

**Grimoire for AdventureQuest Worlds, rebuilt as a native program for Windows, Linux and
macOS.** No Wine and no Flash plugin. The game runs inside the client's window in ArchFiendPlayer,
a fast player based on [Ruffle](https://ruffle.rs) (the same player as
[Void AQW Client](https://github.com/CigFlavoredGum/Void-AQW-Client)). It plays AQW straight from
Artix's servers; no game files are changed.

## Download

Get the latest version from **[Releases](../../releases/latest)**:

| System | File |
| --- | --- |
| Windows 10/11 (64-bit) | `ArchFiend-AQW-Client-windows.zip` |
| Linux (64-bit Intel/AMD) | `ArchFiend-AQW-Client-linux.zip` |
| macOS 11 or newer (Apple silicon and Intel) | `ArchFiend-AQW-Client-macos-universal.zip` |

## What's in it

Everything from Grimoire's menus, with Grimoire's layout, in a dark theme:
- **Bot Manager**: every tab and every command. `.gbot` bots load and save in the original format.
- **Tools**: Fast Travels, Loaders/Grabbers, Hotkeys, Cosmetics, Bank Items, Sets, Eye Dropper,
  Logs, Notepad, Ping Monitor, Set FPS, Immediate Login and DPS Meter.
- **Packets**: the Sniffer, Spammer and Tamperer.
- **Other**: Options, Bank and Camouflage. Press Ctrl+Shift+M to show or hide the menu.
- **Get Bots**: opens the bot collection's web page.

## Plugins

Plugins made for the Windows Grimoire work on Windows, Linux and macOS. Put the DLLs in the Plugins
folder and load them in **Tools > Plugin Manager** (pick one from its list, or use "..." for a DLL
anywhere). Their entries then show in the **Plugins** menu, and bots that use a plugin's commands
load once the plugin is loaded. Their windows use the client's theme.

A plugin option that calls Windows itself (such as MaidRemake's Global Hotkey) works only on
Windows. On Linux and macOS it shows a message instead, and the rest of the plugin keeps working.

The Plugins folder is next to ArchFiend.exe on Windows, `~/.config/ArchFiend/Plugins` on Linux and
`~/Library/Application Support/ArchFiend/Plugins` on macOS.

## Install

### Windows
Unzip and run **ArchFiend.exe**. Keep the `Player` folder and `grimlite-rev.swf` next to it.

### Linux
Unzip, then run `./ArchFiend`. Click the game to type in it, and click the client to type there.
Needs a desktop with X11 or XWayland, and Vulkan or OpenGL drivers. The Eye Dropper can only read
screen colours under X11.

### macOS
Unzip and move **ArchFiend AQW Client** to Applications. One app runs natively on Apple silicon and
on Intel.

macOS doesn't let one program's window sit inside another's, so the game's window is kept exactly
over the client's game area. It moves, resizes, minimizes and hides along with the client. Native
full screen becomes a maximized window.

The app isn't signed with a paid Apple certificate, so macOS blocks it the first time:
1. Click **Done**.
2. Open **System Settings > Privacy & Security**.
3. Scroll down to the message about ArchFiend AQW Client, click **Open Anyway**, then confirm.

After that it opens normally. If macOS says it "is damaged and can't be opened", it isn't
damaged. Run this once in Terminal, then open it as usual:

```
xattr -cr "/Applications/ArchFiend AQW Client.app"
```

## Where your files go

| System | Folder |
| --- | --- |
| Windows | Next to ArchFiend.exe if that folder can be written to (as the old Grimoire), otherwise `%APPDATA%\ArchFiend` |
| Linux | `~/.config/ArchFiend` |
| macOS | `~/Library/Application Support/ArchFiend` |

Settings (`config.cfg`, `BotClientConfig.cfg`, `hotkeys.json`) and the `Bots` and `Sets` folders
are kept there. You can copy them over from your old Grimoire folder.

## Hotkeys

Hotkeys (Tools > Hotkeys) work while the client or the game window is active, as in the original.
`hotkeys.json` from the old Grimoire works.

## Licenses

ArchFiendPlayer is a modified build of Ruffle (MIT / Apache-2.0), based on skua-mugetsu; the
player is licensed under the GPL-3.0. The source the GPL requires for the player is attached to each
release as `ArchFiend-AQW-Client-source.zip`. The licenses are in [LICENSES](LICENSES). The interface
font is Liberation Sans (SIL Open Font License).

## Disclaimer

Unofficial. Not affiliated with, endorsed by or supported by Artix Entertainment, the Ruffle
project or the original Grimoire's authors. AdventureQuest Worlds is a trademark of Artix
Entertainment. Botting may be against AQW's Terms of Service. Use it at your own risk.

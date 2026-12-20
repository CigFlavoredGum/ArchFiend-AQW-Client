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
| macOS 10.15 or newer on Intel, 11 or newer on Apple silicon | `ArchFiend-AQW-Client-macos-universal.zip` |

## What's in it

Everything from Grimoire's menus, with Grimoire's layout, in a dark theme:
- **Bot Manager**: every tab and every command. `.gbot` bots load and save in the original format.
- **Tools**: Fast Travels, Loaders/Grabbers, Hotkeys, Cosmetics, Bank Items, Sets, Eye Dropper,
  Logs, Notepad, Ping Monitor, Set FPS, Immediate Login and DPS Meter.
- **Packets**: the Sniffer, Spammer and Tamperer.
- **Other**: Options, Bank and Camouflage. Press Ctrl+Shift+M to show or hide the menu.
- **Get Bots**: opens the bot collection's web page.

ArchFiend's own additions:
- **C# bot scripts** (Bot > Scripts), see below.
- **Accounts and armies** (Bot > Accounts): save your accounts, then start several clients at once,
  each logged in and running the script you chose. See below.
- **Run tab** in the Bot Manager: statistics while a bot runs (run time, kills, gold, XP, class
  points, reputation, quests, drops, each per hour too), run limits (stop after some minutes, at a
  time, after some quests or at an item quantity) and a stuck check that restarts or stops the bot.
- **Tools > New Client Window** starts another client with its own game window, for a second
  account.
- **Update reminders**: a newer version here is announced in the game window at the start
  (right-click the game > Update reminders turns that off). Settings > Check for Updates looks
  right away.
- **Log files**: the Debug, Script, Drops and Bot logs are also saved to a file each day, kept for
  7 days. Right-click a log in Tools > Logs > Open Log Folder.
- **Smooth motion** for the game, on from the first start (right-click the game to change it).

## C# bot scripts

**Bot > Scripts** runs C# bot scripts (`.cs` files), such as the community collection on
[github.com/auqw/Scripts](https://github.com/auqw/Scripts), on every system. The client keeps that
collection current by itself: a little after start-up it downloads the new or changed scripts into
the `Scripting/Scripts` folder, and **Update Scripts** does it at once. Your own files in that folder
are never touched.

Select a script, then **Start** (a script with settings asks for them first; **Options** changes
them later). **Stop** ends it, and **Compile** only checks it. What a script writes shows in the
window and in Tools > Logs > Script. One bot runs at a time: starting a script stops a running
`.gbot` bot, and starting a `.gbot` bot stops the script. The Run tab works for scripts too.
ArchFiend collects no data.

**Your own scripts:** make a new one from a template (a farm, an army, or one that goes through all
your accounts one after the other) and edit it in your own editor. A template that still needs a
map, a monster or a quest asks for it when you start it.

## Accounts and armies

**Bot > Accounts** holds your accounts. Tick the ones to use, choose a script and press **Start
Selected**: each account opens in its own client, logs in and runs the script, and an army script
gets the accounts as its players. Passwords are stored encrypted, on your computer only. A
script that wants to use them has to ask you first: allow that only for scripts you trust, as it can
then read them.

## Plugins

Plugins made for the Windows Grimoire work on Windows, Linux and macOS. Put the DLLs in the Plugins
folder and load them in **Tools > Plugin Manager** (pick one from its list, or use "..." for a DLL
anywhere). Their entries then show in the **Plugins** menu, and bots that use a plugin's commands
load once the plugin is loaded. Their windows use the client's theme.

MaidRemake's Global Hotkey works on Linux and macOS while the game or one of the client's windows is
in front (on Windows also from other programs). If a plugin calls something else that only Windows
has, the client says so and the rest of the plugin keeps working.

The Plugins folder is in the files folder (see [Where your files go](#where-your-files-go)):
`%APPDATA%\ArchFiend\Plugins` on Windows, `~/.config/ArchFiend/Plugins` on Linux and
`~/Library/Application Support/ArchFiend/Plugins` on macOS.

## Install

### Windows
Unzip and run **ArchFiend AQW Client.exe**. Keep the `Player` folder and `grimlite-rev.swf` next
to it. (Before 1.0.2 the program was named ArchFiend.exe; when updating, you can delete that one.)

### Linux
Unzip, then run **ArchFiend AQW Client** (double-click it, or `./"ArchFiend AQW Client"` in a
terminal). Click the game to type in it, and click the client to type there.
Needs a desktop with X11 or XWayland, and Vulkan or OpenGL drivers. The Eye Dropper can only read
screen colours under X11.

### macOS
Needs macOS 10.15 Catalina or newer on Intel Macs, and macOS 11 Big Sur or newer on Apple silicon.
Unzip and move **ArchFiend AQW Client** to Applications. One app runs natively on Apple silicon and
on Intel.

macOS doesn't let one program's window sit inside another's, so the game's window is kept exactly
over the client's game area. It moves, resizes, minimizes and hides along with the client. Native
full screen becomes a maximized window.

The app isn't signed with a paid Apple certificate, so macOS blocks it the first time:
1. Click **Done**.
2. Open **System Settings > Privacy & Security** (on macOS 10.15 to 12: **System Preferences >
   Security & Privacy > General**).
3. Scroll down to the message about ArchFiend AQW Client, click **Open Anyway**, then confirm.

After that it opens normally. If macOS says it "is damaged and can't be opened", it isn't
damaged. Run this once in Terminal, then open it as usual:

```
xattr -cr "/Applications/ArchFiend AQW Client.app"
```

## Where your files go

| System | Folder |
| --- | --- |
| Windows | `%APPDATA%\ArchFiend` (paste that into Explorer's address bar) |
| Linux | `~/.config/ArchFiend` |
| macOS | `~/Library/Application Support/ArchFiend` |

Settings (`config.cfg`, `BotClientConfig.cfg`, `hotkeys.json`), the `Bots`, `Sets`, `Plugins` and
`Scripting` folders and the `Logs` are kept there, so updating or moving the program never touches
them. You can copy them over from your old Grimoire folder.

Versions before 1.0.2 kept them next to the program on Windows; the first start of a newer version
copies them over by itself. To keep everything next to the program instead (a portable folder, for
example on a USB stick), put an empty file named `portable.txt` next to it.

## Hotkeys

Hotkeys (Tools > Hotkeys) work while the client or the game window is active, as in the original.
`hotkeys.json` from the old Grimoire works.

## Licenses

ArchFiendPlayer is a modified build of Ruffle (MIT / Apache-2.0), based on skua-mugetsu; the
player is licensed under the GPL-3.0. The source the GPL requires for the player is attached to each
release as `ArchFiend-AQW-Client_source.zip`. C# bot scripts are compiled with Roslyn (MIT) and use
CommunityToolkit.Mvvm (MIT) and Newtonsoft.Json (MIT). Plugins are loaded with the help of Mono.Cecil
(MIT). The licenses are in [LICENSES](LICENSES). The
interface font is Liberation Sans (SIL Open Font License).

## Disclaimer

Unofficial. Not affiliated with, endorsed by or supported by Artix Entertainment, the Ruffle
project or the original Grimoire's authors. AdventureQuest Worlds is a trademark of Artix
Entertainment. Botting may be against AQW's Terms of Service. Use it at your own risk.

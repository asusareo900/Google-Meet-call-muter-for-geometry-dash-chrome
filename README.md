# Stream Muter

Mute individual audio sources in a Google Meet call **on your end only**, and optionally auto-mute the whole call when you reach a chosen percentage in a **Geometry Dash** level.

Made for the classic problem: a friend is spamming soundboards on their screenshare and you still want to hear everyone else.

> Only you are affected. Nobody else in the call hears any difference.

## What's in here

|Part|What it does|Folder|
|-|-|-|
|**Chrome extension**|Adds a panel to Google Meet with a mute switch and live level bar for every audio source going to your speakers. Includes the Geometry Dash trigger.|`extension/`|
|**Geode mod (Stream Muter Bridge)**|Reports your Geometry Dash level progress on `http://127.0.0.1:8765` so the extension can react to it. Only needed for the Geometry Dash trigger.|`mod/`|

The extension works fine on its own. The mod is optional.

## Features

* Live list of every audio source in the call, each with a level bar, so you can see which one is making the noise
* Mute or unmute any source individually, rename sources, or **Mute all / Unmute all**
* Works on screenshare audio and soundboards, as long as they arrive as their own source (see [Limitations](#limitations))
* **Geometry Dash trigger:** when your run reaches X%, toggle all sources. Optionally undo it when the attempt ends (death, exit, or level complete)
* Open or close the panel with **Alt+M**

## Requirements

**Extension**

* Chrome (or another Chromium browser), version 111 or newer
* Tested on **Google Meet** only. The manifest also lists Discord, Zoom and Teams web, but those are untested

**Mod (only for the Geometry Dash trigger)**

* Windows
* Geometry Dash **2.2091** (Steam)
* [Geode](https://geode-sdk.org) **6.0.0**

## Install

### 1\. The extension

1. Download `stream-muter.zip` from the [Releases](../../releases) page and unzip it.
2. Open `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the unzipped folder.
5. Open (or refresh) your Meet call. A 🔇 button appears in the bottom-left.

### 2\. The mod (optional)

**Easy way:** download the `.geode` file from [Releases](../../releases) and put it in your Geometry Dash folder under `geode/mods/`, then restart the game.

**Build it yourself:** see [Building the mod](#building-the-mod).

To check it's working, start Geometry Dash and run:

```powershell
curl.exe http://127.0.0.1:8765
```

You should see something like:

```json
{"inLevel":true,"percent":42.50,"attempt":7,"dead":false,"completed":false}
```

## Using it

1. Join a Google Meet call and click the 🔇 button (or press **Alt+M**).
2. Have the noise happen (for example, your friend plays a soundboard clip) and see which row's bar jumps.
3. Click **Mute** on that row. Use ✎ to give it a name, or **Mute all** to silence everything.

### Geometry Dash trigger

In the panel, find the **Geometry Dash trigger** section:

|Setting|What it does|
|-|-|
|**Enabled**|Turns the trigger on or off|
|**At X %**|The level percentage that fires it|
|**Undo when the attempt ends**|Restores your mute settings when you die, exit, or complete the level|
|Status line|Shows `In level: 42.3%` when the mod is connected, or `Mod not detected` when it isn't|

When your run reaches the percentage, all sources are **toggled**: everything is muted, or unmuted if everything was already muted. A few details:

* Starting a practice run past the chosen percentage does not trigger it.
* If the mod disappears while you're muted (for example, you close the game), your sources are restored so you aren't stuck muted.
* Your own individual mutes are respected: with undo on, a source you muted by hand goes back to muted.

## How it works

* **In the call page:** the extension hooks the Web Audio API so every source that plays to your speakers goes through its own volume control that it can mute and measure. Google Meet decodes call audio itself, so this is where the sound can actually be reached.
* **In the game:** the mod hooks `PlayLayer` to track percent, deaths, completion and attempt number, and serves them over a tiny localhost-only HTTP server.
* **Between them:** a small background worker in the extension reads the mod's state, and the page script decides when to trigger.

## Limitations

* **Rows are audio sources, not people.** Meet reuses a few audio channels for whoever is speaking, so a row may carry different people over time.
* **If a soundboard plays through someone's microphone**, it shares a row with their voice. Muting it also mutes them. Separate screenshare audio usually has its own row.
* Rows get new numbers when you refresh or rejoin, and again if someone restarts their screenshare. Re-check with the level bars.
* The mod is **Windows only**, and tied to GD 2.2091 and Geode 6. A game or Geode update may need a rebuild.
* Only Google Meet has been tested.

## Troubleshooting

|Problem|Try this|
|-|-|
|No 🔇 button in Meet|Reload the extension at `chrome://extensions`, then fully refresh the Meet tab and rejoin. The audio hook has to be in place before the call starts.|
|Panel says "None detected yet"|Same as above. Make sure you're actually in the call.|
|Status says "Mod not detected"|Make sure Geometry Dash is running and the mod is enabled in Geode's mod list. Test with `curl.exe http://127.0.0.1:8765`.|
|`curl` works but the panel still says "Mod not detected"|Reload the extension and refresh Meet.|
|Percent doesn't change in `curl`|Check you're in a level (the mod reports `inLevel: false` in menus).|

The panel's **Show debug info** button lists every audio source the extension found. Include it if you open an issue.

## Building the mod

You need:

* [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli) 4.0.0 or newer
* CMake 3.29 or newer
* LLVM/Clang and Ninja (Clang is the supported compiler on Windows; plain MSVC fails to compile Geode's headers)
* Visual Studio Build Tools with the "Desktop development with C++" workload (for the Windows SDK)

Then, in the `mod/` folder:

```powershell
geode config setup          # point it at your Geometry Dash folder (first time only)
geode sdk install           # first time only
geode sdk install-binaries
geode build --ninja
```

The build installs the `.geode` file into your game automatically. Restart Geometry Dash to load it.

## Privacy and security

* Nothing leaves your computer. There are no accounts, analytics, or outside servers.
* The mod's server listens on `127.0.0.1` only and sends no CORS headers, so ordinary websites can't read it.
* The extension injects a script into the Meet page to reach its audio, and reads the mod's state through its background worker. Because that script runs inside the page, Meet's own scripts could in theory read your Geometry Dash percent. If that matters to you, don't enable the trigger.

## Project layout

```
extension/
  manifest.json
  content.js       audio hook, panel, Geometry Dash trigger logic
  relay.js         passes the game state from the extension to the page
  background.js    fetches the mod's state from localhost
mod/
  CMakeLists.txt
  mod.json
  src/main.cpp     Geometry Dash hooks
  src/server.cpp   localhost HTTP server
  src/server.hpp
```

## Credits and disclaimer

Not affiliated with Google, RobTop Games, or the Geode team.

Geometry Dash is a trademark of RobTop Games. Google Meet is a trademark of Google LLC.

Probably wont work with a call with 4+ members haven't tested because i have no friends...

some of this is ai dont worry about it...

## License

MIT. See `LICENSE`.


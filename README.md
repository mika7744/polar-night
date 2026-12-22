# Polar Night

A small, fast PvP client for Minecraft 1.21.11, 26.2 and 26.3 (beta): HUD, visuals, music and quality of life. No cheats.

This page only holds the downloads.

## What is inside

- **HUD:** keystrokes, CPS, ping, armor, potions, counters, minimap and more. Drag every part where you want it.
- **Fights:** combo counter, hit marker, a recap after each fight, warnings for low health or your last totem.
- **Your own crosshair:** draw one for normal and one for when you look at a target.
- **Hitboxes and nametags:** your own colours, lines and animations. Only you see them.
- **Team and enemy lists:** an outline in your colour, only while you can really see the player.
- **Visuals and music:** see-through players with outline and glint, zoom, motion blur, weather, aurora, the song you are playing and optional lyrics.
- **Profiles:** save your setup and share it as a file.

## Install

1. Start the official Minecraft launcher once, then close it. You need your own Minecraft account.
2. Get the newest launcher:
   - **Windows:** [PolarNight-Windows.zip](https://github.com/mika7744/polar-night/releases/latest/download/PolarNight-Windows.zip)
   - **Linux:** [PolarNight-Linux.tar.gz](https://github.com/mika7744/polar-night/releases/latest/download/PolarNight-Linux.tar.gz)
3. Unpack the whole folder and start **Polar Night** (Linux: `bin/Polar Night`).
4. Press **Play**, then start the profile "Polar Night" in the Minecraft launcher.

Windows may warn that it does not know the program. It has no paid certificate.

In the game, **Right Shift** opens the menu.

**Without the launcher** (for example in the Modrinth app): put `polarnight-<version>.jar` from the [newest release](https://github.com/mika7744/polar-night/releases/latest) and Fabric API into the mods folder of a Fabric 1.21.11 profile.

## Minecraft 26.2 and 26.3

The install guide above is for 1.21.11. The newer ones have their own downloads:

| Minecraft | Launcher for Windows | Only the mod |
| --- | --- | --- |
| **26.2** | [PolarNight-26.2-Windows.zip](https://github.com/mika7744/polar-night/releases/download/v0.4.2-mc26.2/PolarNight-26.2-Windows.zip) | [polarnight-0.4.2+26.2.jar](https://github.com/mika7744/polar-night/releases/download/v0.4.2-mc26.2/polarnight-0.4.2+26.2.jar) |
| **26.3 (beta)** | [PolarNight-26.3-Windows.zip](https://github.com/mika7744/polar-night/releases/download/v0.4.2-mc26.3/PolarNight-26.3-Windows.zip) | [polarnight-0.4.2+26.3.jar](https://github.com/mika7744/polar-night/releases/download/v0.4.2-mc26.3/polarnight-0.4.2+26.3.jar) |

- **Launcher:** unpack it, start **Polar Night**, press **Play**, then start the profile "Polar Night 26.2" or "Polar Night 26.3" in the Minecraft launcher.
- **Only the mod, also for Linux:** put it and [Fabric API](https://modrinth.com/mod/fabric-api) into the mods folder of a Fabric profile for that Minecraft version.

Each one has its own folder, so your older worlds stay as they are. They do not update by themselves, look here for a new one.

The 26.3 version was tested only on Linux without a real graphics card, so its speed is not measured. With some NVIDIA drivers Minecraft 26.3 crashes at the start, also without any mod. Then use 26.2.

## Good to know

- New versions of the 1.21.11 client come by themselves when you press Play. Each one is signed, and Settings can go back to the one before.
- It uses its own folder. Your other mods, worlds and profiles stay as they are.
- The launcher never sees your login.
- Some servers forbid some modules, for example freelook. Check the rules of your server.
- At the start the game looks on this page if a newer version is out. It sends nothing about you. Settings can turn it off.
- While you play, your Discord profile shows Polar Night. To hide it, turn off activity sharing in Discord's own settings.
- Lyrics Display is off at first. When it is on, it sends the title, artist, album and length of your song to lrclib.net.

## Other people's work inside

The [Inter](https://github.com/rsms/inter) font (OFL 1.1), [night-config](https://github.com/TheElectronWill/night-config) (LGPL 3.0), [Gson](https://github.com/google/gson) and [Error Prone annotations](https://github.com/google/error-prone) (Apache 2.0), and in the launcher a [Java runtime](https://adoptium.net) (GPL 2 with Classpath Exception, texts in the `legal` folder).

Fabric, Fabric API, Sodium and Simple Voice Chat are not included. The launcher gets them from their own authors.

Polar Night is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.

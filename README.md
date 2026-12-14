<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-on-dark.png">
  <img src="assets/banner-on-light.png" alt="Mavelo Launcher. For Minecraft: Java Edition" width="100%">
</picture>

# Mavelo Launcher

A launcher for Minecraft: Java Edition on Windows. It keeps each way you play in its own instance, installs mods and modpacks from Modrinth, and updates itself.

**[Download the latest version](https://github.com/muhdumaism/mavelo-launcher-releases/releases/latest)**

![The Library, with five instances](assets/library.png)

## What it does

- **Instances.** Separate game folders, each pinned to a Minecraft version and a loader (Vanilla, Fabric, Quilt, Forge or NeoForge), with tabs for content, files, worlds, screenshots and logs.
- **Mods and modpacks.** Browse Modrinth inside the launcher and install modpacks, mods, resource packs and shaders. Mods that others need are added for you, and nothing is installed twice.
- **Content updates.** See what an instance has, by its real name and version, and update one file or all of them.
- **Sharing.** Save an instance as one pack file a friend can open, and open pack files yourself.
- **Servers.** Keep a list of servers, see which are online and how many are playing, and join one with a click.
- **Worlds and screenshots.** Back up worlds by hand or before every launch and restore them, and look through, copy or delete your screenshots.
- **Crash help.** When the game stops with an error, the launcher says in plain words what went wrong and which mod is the likely cause.
- **Skins.** Keep a library of skins with a 3D preview and choose the one your profile wears on your computer.
- **Cosmetics.** A cape, wings, a halo and a top hat that other Mavelo players see on you, and a Mavelo mark beside the names of players who use the launcher. You get them with coins earned by playing. They show in Fabric instances of Minecraft 1.21.11 and 26.1 to 26.4, modpacks included (0.1.8 added every version before 26.4).
- **Java.** The Java each Minecraft version needs is downloaded for you.
- **Discord.** Shows the instance you are playing as your Discord activity.
- **Updates.** The launcher checks for a new version when it starts and installs it from inside the app.

## Install

1. Open the [latest release](https://github.com/muhdumaism/mavelo-launcher-releases/releases/latest) and download the file ending in `x64-setup.exe`.
2. Run it and choose where to install. Any drive works.
3. Start Mavelo Launcher, add a profile under Accounts, make an instance and press Play.

Windows may show "Windows protected your PC" the first time, because the installer is not signed with a paid certificate yet. Choose **More info**, then **Run anyway**.

It needs 64-bit Windows 10 or 11. The interface runs on Microsoft Edge WebView2, which Windows 11 already has; the installer adds it if it is missing.

## Updating

You only download the installer once. When a newer version is out, the top of the Library says so and **Update now** downloads it, checks that it really comes from Mavelo, and restarts the launcher. To have this happen without asking, turn on **Settings, Behavior, Update automatically**.

## Good to know

- **Accounts.** Microsoft sign-in is not available yet. For now the launcher uses offline profiles, which play singleplayer, LAN worlds and servers that run in offline mode.
- **Mavelo account.** Optional, and only for coins and cosmetics. Create it on the Accounts page with an email and a password. It is separate from your Minecraft account. If you forget the password, **Forgot password** on the sign-in form emails you a code to set a new one. You can also change the password or delete the account there.
- **Where your games live.** Instances, worlds and downloads are kept apart from the program. Move them to another drive under **Settings, Resources, Data folder**.
- **Privacy.** No analytics and no telemetry. The launcher talks to Mojang, Fabric, Quilt, Forge, NeoForge, Modrinth and this page, only to download what you ask for and to look for updates, and to the servers on your Servers page to show their status. If you make a Mavelo account, Mavelo's server keeps its email, coins and cosmetics; while you play signed in, the launcher tells that server once a minute that your player is in a game, and the game sends it the IDs of the players around you to find out which of them use Mavelo. Switch this off under **Settings, Features**, or delete the account on the Accounts page. If your network cannot find a download server, it asks Cloudflare's or Google's public lookup service for the address.
- **Forge and NeoForge.** New in 0.1.6. Setting one up takes a minute or two the first time an instance starts. If it fails, please open an issue.
- **Not supported yet.** Systems other than Windows.

## Problems and requests

Open an [issue](https://github.com/muhdumaism/mavelo-launcher-releases/issues) and say what you did, what happened, and which version you have (**Settings, Behavior**). For a crash, the instance's **Logs** tab has the game log.

## About this page

This repository holds the installers and nothing else. The "Source code" files GitHub attaches to every release contain only this page.

Mavelo Launcher is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft. Minecraft is sold at [minecraft.net](https://www.minecraft.net).

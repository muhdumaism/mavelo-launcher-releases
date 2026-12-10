<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-on-dark.png">
  <img src="assets/banner-on-light.png" alt="Mavelo Launcher. For Minecraft: Java Edition" width="100%">
</picture>

# Mavelo Launcher

A launcher for Minecraft: Java Edition on Windows. It keeps each way you play in its own instance, installs mods and modpacks from Modrinth, and updates itself.

**[Download the latest version](https://github.com/muhdumaism/mavelo-launcher-releases/releases/latest)**

![The Library, with five instances](assets/library.png)

## What it does

- **Instances.** Separate game folders, each pinned to a Minecraft version and a loader (Vanilla, Fabric or Quilt), with tabs for content, files, worlds and logs.
- **Mods and modpacks.** Browse Modrinth inside the launcher and install modpacks, mods, resource packs and shaders. Mods that others need are added for you, and nothing is installed twice.
- **Content updates.** See what an instance has, by its real name and version, and update one file or all of them.
- **Skins.** Keep a library of skins with a 3D preview and choose the one your profile wears on your computer.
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
- **Where your games live.** Instances, worlds and downloads are kept apart from the program. Move them to another drive under **Settings, Resources, Data folder**.
- **Privacy.** No analytics and no telemetry. The launcher talks to Mojang, Fabric, Quilt, Modrinth and this page, only to download what you ask for and to look for updates.
- **Not supported yet.** Forge and NeoForge, and systems other than Windows.

## Problems and requests

Open an [issue](https://github.com/muhdumaism/mavelo-launcher-releases/issues) and say what you did, what happened, and which version you have (**Settings, Behavior**). For a crash, the instance's **Logs** tab has the game log.

## About this page

This repository holds the installers and nothing else. The "Source code" files GitHub attaches to every release contain only this page.

Mavelo Launcher is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft. Minecraft is sold at [minecraft.net](https://www.minecraft.net).

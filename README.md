<p align="center">
  <img src="assets/gumbot.png" width="128" alt="Gumbot logo: a white robot blowing a pink gum bubble">
</p>

<h1 align="center">Gumbot</h1>

<p align="center">
  A bot client for AdventureQuest Worlds, for Windows 10 and 11.<br>
  Several accounts in one window, scripts that pick up where they stopped, and updates that install themselves.
</p>

<p align="center">
  <a href="https://github.com/angelosolis/Gumbot/releases/latest"><img src="https://img.shields.io/github/v/release/angelosolis/Gumbot?label=latest%20version&color=ff5fa2" alt="Latest version"></a>
  <a href="https://github.com/angelosolis/Gumbot/releases"><img src="https://img.shields.io/github/downloads/angelosolis/Gumbot/total?label=downloads&color=ff5fa2" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2b2b2b" alt="Windows 10 and 11">
</p>

## Download

**[Download the latest Gumbot installer](https://github.com/angelosolis/Gumbot/releases/latest)**

1. On the release page, download `Gumbot-Setup-<version>.exe`.
2. Run it. Windows may show "Windows protected your PC", because the installer is not signed.
   Choose **More info**, then **Run anyway**.
3. Gumbot opens when the installer finishes.

It installs for your Windows user only, needs no administrator rights, and brings everything it needs with it
(there is nothing else to install, not even Flash or .NET).

## What it does

**Many accounts, one window**
- Every account is a tab in the same window, with its character picture, map and what it is doing.
- Start several accounts at once, each with its own class and server.
- A small floating panel shows every account's progress while the window is minimized.

**Scripts**
- A searchable script library with goals, and the settings beside each script.
- A dailies board, and a Party page that runs an ultra boss with all your accounts in sync.
- A script that stops, gets stuck or finishes is highlighted, with the reason.

**Keeps going without you**
- "While you were away": gold, levels, items and deaths per account since you left.
- If Gumbot or the PC closes by accident, it opens the same accounts again and restarts their scripts.
- A password-protected page for your phone, on your own Wi-Fi, to see logs and start or stop scripts.

**Fast and light**
- The game runs on a Ruffle-based player made for AQW instead of the old Flash plugin: smoother, with far less memory.
- Switches for frame rate, effects and other players' animations.
- Themes, and a Simple mode with one account and its scripts, nothing else.

## Updates

An installed Gumbot looks at this page when it starts and every 6 hours. When there is a newer version it
downloads the installer, checks it against the release (SHA-256), and installs it once no game is open.
Gumbot closes, updates and opens again, and accounts that were farming start again by themselves.

- Your accounts, settings and scripts are kept.
- Both steps can be switched off on the **Updates** page, where **Update and restart** also installs at once.
- If an update fails, the Gumbot you had opens again.

## Questions

**Where is my data?**
In `%APPDATA%\Gumbot`. Account details stay on your PC; Gumbot sends them only to the game's own servers when it logs in.

**How do I remove it?**
Windows Settings → Apps → Gumbot → Uninstall. It asks whether to delete your saved accounts and scripts too.

**Is this the source code?**
No. This repository holds the installers only.

## Credits

Gumbot is a modified version of [VibeSkua](https://github.com/NinjaXz/VibeSkua) by NinjaXz, which is based on
[Skua](https://github.com/auqw/skua). The game runs on a player built on [Ruffle](https://ruffle.rs).
Thanks to everyone who works on them and on the community scripts.

## Fair warning

Gumbot is not made by, connected to or endorsed by Artix Entertainment. Botting is against the game's rules, and
an account that uses a bot can be banned. You use Gumbot at your own risk.

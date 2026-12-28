<div align="center">

<img src="DiscordAssets/ntvstrap.png" width="128" alt="NTVStrap">

# NTVStrap

**A custom bootstrapper for Roblox.**

[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![downloads](https://img.shields.io/github/downloads/VananaSploit/NTVStrap/total)](https://github.com/VananaSploit/NTVStrap/releases)
[![release](https://img.shields.io/github/v/release/OWNER/NTVStrap)](https://github.com/VananaSploit/NTVStrap/releases/latest)

</div>

NTVStrap is a custom bootstrapper for Roblox, built on [Bloxstrap](https://bloxstraplabs.com/). It replaces the stock
launcher with one you control — multiple accounts, your own Discord presence, engine settings the official client
doesn't expose, and a launcher that looks the way you want it to.

If you run into a bug, please [open an issue](https://github.com/VananaSploit/NTVStrap/issues/new/choose).

> [!NOTE]
> NTVStrap is an application for **Windows 10 and above**. For other operating systems, such as macOS and various
> Linux distributions, you can try [AppleBlox](https://github.com/AppleBlox/appleblox) and
> [Sober](https://sober.vinegarhq.org/) respectively.

## Install

Download `NTVStrap.exe` from the [latest release](https://github.com/VananaSploit/NTVStrap/releases/latest) and run it.

That's the whole install. It is a **single 71 MB file** with the .NET runtime bundled inside it, so there is no
framework to install first and nothing to unzip — copy it to any Windows 10 or 11 PC and double-click it. First
launch takes a few seconds longer while the bundle unpacks itself; after that it starts in about two.

## Features

* **Account manager** — keep several Roblox accounts and launch the client as any of them
  * Sign in through the real Roblox login page, or paste a `.ROBLOSECURITY` cookie if you prefer
  * Cookies are encrypted with Windows DPAPI for your user account and never leave the machine
  * Live status for every account: avatar, whether they're online, and the name and artwork of the
    experience they're in — updated in real time, so you can see an account that's playing on another PC
  * Launch two accounts side by side, or keep it to one, with a single switch
* **Your own Discord Rich Presence**
  * Shows the experience you're in, who made it, how long you've been playing, and your avatar
  * Also shows a status while you're sitting in the launcher itself, and hands over cleanly when a game starts
  * Runs on its own Discord application, so the card carries your name and your artwork
* **Unrestricted FastFlags editor** — apply flags the official client won't let you set, including ones outside
  Roblox's [allowlist](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
* **Global Basic Settings editor** — raise the frame rate cap, toggle quality levels and more
* **Detailed server information** using [RoValra](https://www.rovalra.com/)'s API, plus server location via
  [ipinfo.io](https://ipinfo.io/) and estimated server uptime
* **Support for Roblox Studio**
* **Channel switcher** — pin yourself to a specific Roblox deployment channel
* **Mods** — custom fonts, classic 2006 and 2013 cursors, the pre-2020 avatar editor background, pre-2014 character
  sounds, and your own files dropped into the client
* **Make it yours** — light and dark themes, custom themes, a custom bootstrapper dialog, your own icon and title,
  and the NTVStrap icon stamped onto the Roblox window itself
* **Cache cleaner** — clear the Roblox cache automatically on a schedule, or never
* **Custom integrations** — launch other programs alongside Roblox automatically
* Multi-instance launching, activity tracking, desktop shortcuts and more

## Building from source

You need the [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0) (or newer — the SDK builds `net6.0-windows`
fine) and Windows.

```powershell
git clone https://github.com/OWNER/NTVStrap.git
cd NTVStrap
dotnet publish NTVStrap/NTVStrap.csproj -c Release
```

The finished executable lands at:

```
NTVStrap\bin\Release\net6.0-windows\win-x64\publish\NTVStrap.exe
```

> [!IMPORTANT]
> Use `dotnet publish`, not `dotnet build`. A plain build produces a small launcher stub that needs several hundred
> runtime files sitting next to it; only `publish` produces the standalone single-file executable that the installer
> expects.

## Credits

NTVStrap is built on [Bloxstrap](https://github.com/bloxstraplabs/bloxstrap) by pizzaboxer and its contributors.

* [Bloxstrap](https://github.com/bloxstraplabs/bloxstrap) — the bootstrapper this is based on
* [Valra](https://github.com/NotValra) for providing [RoValra](https://www.rovalra.com/)'s API
* [WPF UI](https://github.com/lepoco/wpfui) for the interface toolkit
* Other independent contributors

## License

Licensed under the [MIT License](LICENSE), as inherited from Bloxstrap.

---

<div align="center">

*NTVStrap is not affiliated with, endorsed by, or sponsored by Roblox Corporation.*

</div>

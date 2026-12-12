# Shin Megami Tensei III Nocturne HD Remaster — Unofficial Native Mac Port (Test Build)

**Playtesters wanted.** If you have an Apple Silicon Mac and own the Windows HD Remaster, even 15–30 minutes of play can help. Try entering a name, playing with a controller or changing resolution. Please [tell me what happened](#how-to-report-bugs--join-discord), including what worked.

[**Get the test build**](https://github.com/nocturne-hd-mac-lab/nocturne-hd-mac/releases/latest) · [**Set it up**](handbook.md#quick-start) · [**Check known issues**](known-issues.md)

This unfinished build is unofficial. It contains no game files. The app is closed source and Apple has not notarized it. Read [what setup changes](technical-notes.md#package-checks) before running it.

## What Is This?

I’m a Japanese student working on a native Apple Silicon version of the Windows HD Remaster. The converter runs on your Mac using your own purchased installation and any DLC you own.

## Current Status & What Needs Testing

The app targets 30 fps in gameplay and offers [eight languages](handbook.md#choose-a-language). The [test record](known-issues.md) separates automatic startup checks from actual play on specific builds.

Our first outside tester used an M6 Mac mini on macOS 27. Their reports led to changes to English text, fullscreen resolution and Xbox input. I’d especially like to hear whether those changes work on your setup.

- **Hardware** — 8 GB or 16 GB Macs, external displays, controllers over USB or Bluetooth, and folder access on external drives.
- **Gameplay** — name entry in each language, DLC screens, mid-game and late-game progression, and full playthroughs in languages other than Japanese.

## Requirements

- An Apple Silicon Mac and your own Windows game folder containing `GameAssembly.dll`. [Get your files on a Mac](handbook.md#obtain-the-windows-files-on-a-mac) if you don’t have a Windows PC.
- [Python 3.11 for macOS](https://www.python.org/downloads/macos/) (universal2 installer) and an internet connection for first setup.
- [Plan for 36 GB of free space](handbook.md#before-you-begin) on the output drive once the Windows files, app and converter are in place. Back up important saves before testing.

## Quick Install

Follow the [seven setup steps](handbook.md#quick-start). Keep Terminal open until you see `Setup finished.` You can repeat the same command after an interruption. Updates can reuse compatible files.

### Quick Tips

- [Setup stopped or loading seems stuck](handbook.md#if-something-goes-wrong)
- [Change language or enter a name](handbook.md#choose-a-language)
- [Choose an external drive or reuse previous files](handbook.md#setup-options)
- [Review the manual setup](handbook.md#advanced-manual-setup)

## How to Report Bugs & Join Discord

Use [GitHub Issues](https://github.com/nocturne-hd-mac-lab/nocturne-hd-mac/issues) or the [tester Discord](https://discord.gg/YPFDF6Q9C9). An AI assistant on Discord helps answer setup questions and translates messages between us.

Include your Mac model and chip, macOS version, identifiers from `version.json`, what you tried, what you expected and what happened. Mark spoilers for mid-game, late-game or ending details and screenshots.

[Remove personal details from a copy of the log](handbook.md#logs-and-bug-reports) and share only the relevant error lines. If in doubt, describe the symptom without attaching anything. Never upload game files, converted materials or saves.

## FAQ

### Was this built with AI?

Yes. I work solo with substantial help from Codex and Claude. I test on my Mac and rely on volunteers to find problems on other setups.

### Where are the game files? Can I play without owning the Windows version?

You need your own purchased Windows copy. The package contains the tools to convert it locally.

### Why is it 30 fps? Will there be a 60 fps mode?

The game follows the original HD Remaster’s 30 fps gameplay rate. No 60 fps mode is planned.

### Is the source code public?

The package includes the [setup and converter scripts](handbook.md#advanced-manual-setup) and checksums. The app source remains private. If that makes you uncomfortable, please wait.

### Does this work on Intel Macs?

No. The app requires Apple Silicon.

### Is this related to Magatama (the PS2-based Nocturne project)?

No. Magatama is based on the PS2 game. This project uses your Windows HD Remaster files.

### Where are saves kept?

See [the save location](handbook.md#configure-materials-and-open-the-app). Setup leaves saves alone. Save compatibility and migration still need testing.

## Disclaimers

- This is an unofficial, unfinished fan project and is **not** affiliated with, sponsored by, or endorsed by ATLUS or SEGA.
- ©ATLUS ©SEGA. All original game assets, characters, and trademarks belong to their respective owners.
- Bundled `ffmpeg` and `ffprobe` tools include their LGPL licenses, corresponding source, and rebuild instructions inside `media-tools/`.

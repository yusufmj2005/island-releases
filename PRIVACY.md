# Island privacy policy

_Last updated: 22 December 2026_

Island is a Windows app sold by **Almost Intelligent** through Whop. This policy explains what
Island does with your information. In short: almost everything stays on your PC.

## What stays on your PC

Island keeps these in `%APPDATA%\Island` (or `%LOCALAPPDATA%\IslandNative` for the separate preview installation) on your computer, and never sends them anywhere:

- your settings, timers and recent apps list;
- what's playing, your volume, battery level, and which apps use your microphone or camera;
- screenshot previews (Island only shows them; it doesn't upload them);
- a diagnostics log (`island.log`), which you can choose to send us when asking for help.

While music is playing, Island also reads the sound your PC is playing, live, to draw the moving bars on the island. It only measures how loud the bass, middle and treble are at each moment; the sound is never recorded, saved or sent anywhere.

## Game Mode

Island uses the foreground game's executable path to identify it and save any per-game preferences locally. It reads performance counters from Windows and, when available, NVIDIA FrameView. With LAN ping enabled, Island sends a small echo request to your default gateway while the overlay is active. Island does not send game names or performance readings to Almost Intelligent.

## What Island sends: the licence check

When Island starts, and a few times a day while it runs, it checks that your licence is valid.
It sends our licence server:

- **your licence key**, and
- **an anonymous ID for your PC**: a one-way scrambled form (SHA-256) of Windows' machine ID.
  It identifies "the same PC" for the one-PC-per-key rule, but can't be turned back into
  anything about you or your computer.

The licence server runs on **Cloudflare Workers**. It asks **Whop** whether your key belongs to an
active Island membership, and stores the anonymous PC ID on that membership so the key works on
one PC at a time. Like any web service, Cloudflare records basic request details (such as the
time, IP address and approximate location) in logs that are kept for a few days for running and
debugging the service.

Island checks GitHub for updates and downloads installers from GitHub. These requests include the app version and normal network information such as your IP address. They do not include your licence key or media activity.

Island sends nothing else: no analytics, no tracking, no ads, and nothing about what you play,
open or do.

## Payments and your account

Purchases, billing and your Whop account are handled by Whop under
[Whop's privacy policy](https://whop.com/privacy/). We see what Whop shows sellers, such as your
Whop username, email and membership status, and use it only to provide Island and support.

## Your choices

- Uninstalling Island removes the app. To remove your local data too, delete `%APPDATA%\Island` or the separate preview folder `%LOCALAPPDATA%\IslandNative`.
- **Settings → Licence → Remove** clears your licence from the PC and the PC ID from your
  membership.
- To ask about or delete information connected to your membership, message us through
  [Island's Whop page](https://whop.com/almost-intelligent/island-c0/).

## Changes

If this policy changes, the new version will be posted here with a new date.

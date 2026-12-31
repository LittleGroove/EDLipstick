<p align="center"><img src="icon.png" width="128" alt="ED Lipstick's icon: a lipstick"></p>

# ED Lipstick

A live dashboard and ship voice for Elite Dangerous, on Windows 10 and 11 (64-bit).

It reads the journal the game writes and shows where you are, your ship, fleet and stored modules, the system map,
missions, mining, markets, construction and exobiology. And it gives your ship a voice: callouts for combat, fuel,
docking, mining and exobiology, NPC chat in each sender's own voice, and crew chatter.

This page holds the releases. The source is private for now.

**Setting up the extras** (the AI you talk to, other voices, translation): see [SETUP.md](SETUP.md). ED Lipstick
includes none of them: each is a service you sign up for, or run yourself, with your own key.

## Install

1. Download `EDLipstick.exe` from the [latest release](../../releases/latest).
2. Run it. It asks first, then installs itself for your Windows account (no administrator rights needed):
   - the program goes in `%LOCALAPPDATA%\Programs\ED Lipstick\`, your settings and data in `%LOCALAPPDATA%\ED Lipstick\`;
   - it adds a Start Menu shortcut, and an entry in Windows Settings › Apps.

Windows SmartScreen may warn that the file comes from an unknown publisher, because it isn't signed. Choose
**More info**, then **Run anyway**.

## Updates

Each time it starts, ED Lipstick looks here for a newer release. If there is one, it asks first. Then it downloads it,
checks it against the checksum GitHub records, and restarts on the new version.

**Betas:** to try new versions before they're finished, turn on **Beta releases too** in Settings › Online services ›
Updates. Betas are the releases marked *Pre-release* (v0.2.0-beta.1 and so on). Turn it off again to wait for the next
full release.

To stop the check, turn off **Updates (GitHub)** in the same place.

## Online services

Settings › Online services lists every service ED Lipstick contacts, what each is for and what it sends. Each one can
be turned off.

## Uninstall

Windows Settings › Apps › ED Lipstick › Uninstall. It asks whether to delete your settings and data too.

## Licence

All rights reserved: see [LICENSE](LICENSE). The licences of the open-source software ED Lipstick is built with are in
the program (Settings › About) and attached to each release.

ED Lipstick was created using assets and imagery from Elite Dangerous, with the permission of Frontier Developments
plc, for non-commercial purposes. It is not endorsed by nor reflects the views or opinions of Frontier Developments.
The Elite Dangerous game data it uses remains the property of Frontier Developments plc, and is used as Frontier's
[Elite Dangerous Media Usage Rules](https://forums.frontier.co.uk/threads/elite-dangerous-media-usage-rules.510879/)
allow. Elite Dangerous is a trademark of Frontier Developments plc. ED Lipstick is made by players: it isn't made,
endorsed or supported by Frontier Developments.

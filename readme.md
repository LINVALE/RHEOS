# RHEOS 2.0 for Roon and HEOS

Play music from Roon on HEOS speakers, Denon receivers and Marantz players. RHEOS discovers your rooms, uses their HEOS names and lets you play them individually or together.

**RHEOS 2.0 is in beta.** The current beta build is `0.20.0.26`. Roon Extension Manager still installs the original `0.9.5-2` release. If you already use that version, keep your installation and settings in place while we finish testing the upgrade.

[Release options](#which-version-should-i-use) · [Roon setup](#set-up-roon-for-the-20-beta) · [FlightDeck for Roon](https://github.com/LINVALE/FlightDeck) · [Report a problem](https://github.com/LINVALE/RHEOS/issues)

## What’s new in 2.0

- **Track information and album art.** See the current track, artist, album and cover in the HEOS app and on compatible displays, including older HEOS systems. Artwork depends on the source and display.
- **Gapless playback.** Tracks with matching audio formats can flow together while the display moves to the next song. A change of format or sample rate can introduce a short break.
- **Fixed groups.** Save the Kitchen and Living Room as *Downstairs* and select them as one zone in Roon. Adjust the volume of the whole group or an individual room.
- **Automatic resolution.** RHEOS reports the capabilities of each player or group leader to Roon. Compatible players support FLAC up to **24-bit/192 kHz**. A first-generation HEOS HS1 playing alone or leading a group is limited to **16-bit/48 kHz**. Other rooms can still play at higher rates.
- **Simpler setup.** RHEOS discovers the players on your network. Choose the rooms you want in Roon without writing a separate configuration file for each one.

The original bridge used Squeeze2UPnP. RHEOS 2.0 manages tracks through the player’s own HEOS queue, which allows track information to change as the music plays. It still uses UPnP and DLNA for parts of the connection.

## Using Roon Ready equipment

Suppose you have an older HEOS speaker in the kitchen and a Roon Ready Marantz in the living room. To play them together, choose the **RHEOS output for each room**. For the Marantz on its own, you can still select its native Roon Ready output.

Roon treats the native Roon Ready output and the RHEOS output as different types. They can coexist, but they cannot join the same synchronised Roon group. See [Roon’s guide to zones](https://help.roonlabs.com/portal/en/kb/articles/zone).

## Which version should I use?

| Installation | Version | What to do |
| --- | --- | --- |
| Roon Extension Manager | Original RHEOS `0.9.5-2` | Keep your existing installation. The [proposed Manager change](https://github.com/TheAppgineer/roon-extension-repository/pull/27) adds persistent storage for 2.0. |
| RHEOS 2.0 beta | `0.20.0.26` for Linux AMD64 and ARM64 | Use the installer and update instructions supplied with the beta. Keep the original data directory and make a backup first. |
| Original Docker release | `rheos/roon-extension-rheos:0.9.5-2` | This explicit tag identifies the original release for AMD64, ARM64 and 32-bit ARM. Retain your original configuration. |

For a new installation of the original bridge, use [Roon Extension Manager](https://github.com/TheAppgineer/roon-extension-manager).

The [Docker Hub tags](https://hub.docker.com/r/rheos/roon-extension-rheos/tags) include both generations. The 2.0 beta needs its own persistent storage and setup. Changing the image on an existing Manager installation alone will not migrate it. Please run only one RHEOS bridge for your rooms.

This repository contains earlier source files. The 2.0 beta ships separately. The [original README](https://github.com/LINVALE/RHEOS/blob/05a6b2134550e4113ddf0db550c036f544d9c69c/readme.md) is available for historical reference.

## Set up Roon for the 2.0 beta

Use an always-on Linux host with Docker Engine and Compose v2 on the same network as Roon Server and your HEOS players. A wired connection for the host is preferable. Start with the room volumes low.

1. Turn on **Squeezebox Support** under **Roon → Settings → Setup**.
2. Install RHEOS using the beta instructions. Under **Settings → Extensions**, enable **RHEOS** if prompted.
3. In **Settings → Audio**, enable the RHEOS Squeezebox outputs you want and name the rooms.
4. For **each enabled RHEOS output**, open **Device Setup → Show Advanced** and set **Use FLAC Compression** to **Yes**.
5. Start with one room. Once it plays correctly, add the other rooms and create any fixed groups you want.

### Things to know before listening

- The beta requires FLAC from Roon. PCM input is unsupported. Use Roon or FlightDeck to seek within a track. The HEOS timeline shows progress but cannot seek in the Roon stream.
- Returning to Roon can replace that room’s existing HEOS queue.
- Supported receivers can expose Main and Zone 2. Zone 3 is currently unsupported. Switching between music and TV or ARC audio is still being tested.

## FlightDeck for Roon

[FlightDeck 0.9.14](https://github.com/LINVALE/FlightDeck) is a separate, optional Roon extension. Open a phone, tablet or TV browser to see every room, browse albums, control playback and volume, or display full-screen artwork. It works with both RHEOS and native Roon Ready rooms.

[Install or update FlightDeck](https://github.com/LINVALE/FlightDeck/blob/main/release/INSTALL-DOCKER.md), enable **FlightDeck** in Roon, then open `http://flightdeck.local:8440/` or use the server’s LAN address. If you already have FlightDeck, update that installation. The [FlightDeck Manager listing](https://github.com/TheAppgineer/roon-extension-repository/pull/26) is under review.

## Feedback and acknowledgements

[Open an issue](https://github.com/LINVALE/RHEOS/issues) with the RHEOS build, player model, room or group, track, approximate time and what you heard. Include the last action you took in Roon or HEOS. Keep private configuration files, credentials and unredacted logs out of public reports.

Thanks to the beta testers and to the authors of [heos-api](https://github.com/juliuscc/heos-api) and [Squeeze2UPnP](https://github.com/philippe44/LMS-to-uPnP) for their contributions to the original bridge.

RHEOS is an independent community project.

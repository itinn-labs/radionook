<p align="center"><img src="docs/images/app-icon.png" width="88" height="88" alt=""></p>
<h1 align="center">RadioNook</h1>
<p align="center">Your radio stations, one click from the Mac menu bar.</p>
<p align="center"><a href="https://radionook.itinn.eu/">radionook.itinn.eu</a> · macOS Sonoma 14 or later · English and Slovenčina</p>

## Install on your Mac

Check [Releases](https://github.com/itinn-labs/radionook/releases) for availability. Once a stable release is available, follow these steps.

1. Download **RadioNook.zip** from [radionook.itinn.eu](https://radionook.itinn.eu/).
2. Open the ZIP and drag **RadioNook.app** into **Applications**.
3. Launch RadioNook from Applications. Look for the radio icon in your menu bar.

RadioNook runs on Apple silicon and Intel Macs with macOS 14 or later. It checks GitHub for signed updates using [Sparkle](https://sparkle-project.org/). Click the version in the footer to check manually or turn automatic checks off. When a new version is available, a download button appears next to the version.

## Get started

RadioNook starts with an empty library. Choose **Find radio stations** to search by name, country or genre, select a few results and name your first playlist. Each playlist becomes a group in the player.

Already have your own stations? Import an M3U file, paste a playlist or enter its URL. For a single station, choose **Add a station** and paste its name and stream URL together as an M3U entry. **Create a playlist with AI** prepares a prompt you can copy to an assistant of your choice. Review the links before importing the reply.

## Light and dark themes

Click **Appearance** next to the language menu in the footer. Choose **Light** or **Dark**, or leave **System** selected to follow macOS. The menu bar player and widget change together.

<table>
  <tr>
    <th width="50%">Light</th>
    <th width="50%">Dark</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/menu-player-light.png" width="410" alt="Light menu bar player showing Dusk Avenue playing Summer on Film and three stations in Daily mix."></td>
    <td align="center"><img src="docs/images/menu-player.png" width="410" alt="Dark menu bar player showing the same song, playlist and playback controls."></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/mini-player-light.png" width="340" alt="Light desktop widget showing the current song, next track and volume control."></td>
    <td align="center"><img src="docs/images/mini-player.png" width="340" alt="Dark desktop widget showing the same track and controls."></td>
  </tr>
</table>

*The screenshots use fictional stations, sample tracks and original illustrations.*

**Menu bar player** — Click a station to listen. Star your favorites or use the moon button at the top to set a sleep timer. **Schedule & Queue** shows upcoming songs and programs when the broadcaster supplies them.

**Mini player** — Keep the widget on your desktop or pin it above other windows. RadioNook remembers whether you left it open or closed when you quit. Music continues when you close the menu bar panel.

## Manage your stations

- **Playlists → Manage playlists** lets you rename, edit, delete or export a playlist. Click a station image to choose a local picture.
- **Refresh Info** checks for new song and program information.
- **Rescan Stations** reloads linked playlists and checks stream availability. Detach a linked playlist to edit it locally.
- **About & Credits** opens from the version button in the footer. Right-click a cover to see its source.

## Artwork and privacy

Online artwork lookup is off by default. You can enable it in **Playlists** or **About & Credits**. Your Mac then sends artist names and song titles to MusicBrainz to find missing covers, requests matching thumbnails from the Cover Art Archive and loads station logos from links in playlists or Radio Browser. Lookups can include other visible stations, upcoming songs and tracks in history or favorites, even while playback is paused.

RadioNook caches downloaded thumbnails in memory for up to 15 minutes. Turning lookup off clears the optional artwork cache. Images you choose yourself stay in your library on this Mac.

Your playlists, favorites and listening history are stored locally. RadioNook connects directly to stations and their metadata providers for playback, program information and broadcaster artwork. Station searches send your search terms and filters to Radio Browser. Loading a remote playlist or checking streams also contacts those servers. These services can see your IP address.

**Share plays with Radio Browser** is off by default. Click the version in the footer to change it in **About & Credits**. When enabled, starting a station saved from Radio Browser sends its directory ID to help rank popular stations. [Radio Browser keeps the IP address for 24 hours](https://www.radio-browser.info/faq) to avoid counting repeat plays. Turning this off stops future reports.

Pasted stations and M3U imports have no directory ID. RadioNook never reports their playback. Exported M3U files omit directory IDs.

## Credits

[MusicBrainz](https://musicbrainz.org/) provides core music metadata under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The [Cover Art Archive](https://coverartarchive.org/) is a joint project of MusicBrainz and the [Internet Archive](https://archive.org/). Artwork belongs to its respective rights holders.

[Radio Browser](https://www.radio-browser.info/) powers station discovery with a community-maintained directory. The directory data is in the public domain. Trademarks, station logos and broadcasts belong to their respective rights holders.

RadioNook is an independent project. None of these services or broadcasters sponsor or endorse it.

## Listening notice

RadioNook is a free radio player for personal listening. Your Mac connects directly to the stream URLs you select. Each provider sets its own listening terms and geographic restrictions. Please check those terms before listening or using a stream elsewhere. Installing RadioNook grants no additional rights to record, rebroadcast or redistribute programming or artwork.

Published by itinn s.r.o.

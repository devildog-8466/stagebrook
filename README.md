<p align="center">
  <img src="assets/feature-graphic-1024x500.png" alt="Stagebrook — Your Jellyfin library, on Android & Linux" width="820">
</p>

# Stagebrook

**Your Jellyfin library on Android and Linux.**

Stagebrook is a player for a Jellyfin media server that you (or someone you know) run. On Android, sign in, browse your movies, shows, and home videos, then stream, download, or send playback to a TV. On Linux, install the Debian package for Debian, Ubuntu, and Linux Mint, or run the AppImage on other distributions.

- Live site: [https://devildog-8466.github.io/stagebrook/](https://devildog-8466.github.io/stagebrook/)
- Android APK `1.7.6`: [Stagebrook-1.7.6.apk](https://github.com/devildog-8466/stagebrook/releases/download/android-v1.7.6/Stagebrook-1.7.6.apk)
- Android release: [https://github.com/devildog-8466/stagebrook/releases/tag/android-v1.7.6](https://github.com/devildog-8466/stagebrook/releases/tag/android-v1.7.6)
- Linux / `.deb`: [https://devildog-8466.github.io/stagebrook/linux.html](https://devildog-8466.github.io/stagebrook/linux.html)
- Linux package `1.0.0-71`: [downloads/stagebrook_1.0.0-71_all.deb](downloads/stagebrook_1.0.0-71_all.deb) · [Linux release](https://github.com/devildog-8466/stagebrook/releases/tag/linux-v1.0.0-71)
- Other Linux distros (AppImage) `1.0.0-71`: [Stagebrook-1.0.0-71-x86_64.AppImage](https://github.com/devildog-8466/stagebrook/releases/download/linux-v1.0.0-71/Stagebrook-1.0.0-71-x86_64.AppImage) · [AppImage release](https://github.com/devildog-8466/stagebrook/releases/tag/linux-v1.0.0-71)
- Privacy policy: [https://devildog-8466.github.io/stagebrook/privacy-policy.html](https://devildog-8466.github.io/stagebrook/privacy-policy.html)
- Contact: [stagebrook-dev@proton.me](mailto:stagebrook-dev@proton.me)

**Android 8.0+ · APK 1.7.6** · **Linux `.deb` 1.0.0-71** · **No ads · No tracking** · **Self-hosted Jellyfin** · Google Play coming soon

## Android

Download [`Stagebrook-1.7.6.apk`](https://github.com/devildog-8466/stagebrook/releases/download/android-v1.7.6/Stagebrook-1.7.6.apk) (3.1 MB, 3,289,330 bytes) for Android 8.0+. Package `org.poppy.stagebrook`, version `1.7.6` (`versionCode 17`). SHA-256: `0bf67d613112f6829c1d16157a3f66c72ccaf1ac7f164f196fcdb3cf2c5d8d08`. See the [GitHub Release](https://github.com/devildog-8466/stagebrook/releases/tag/android-v1.7.6) for install notes. Google Play coming soon.

Alternate download: [Stagebrook-1.7.6.apk mirror](https://devildog-8466.github.io/stagebrook/downloads/Stagebrook-1.7.6.apk).

**What's new in Android 1.7.6:** Smart resume rewinds based on how long you have been away and shows a recap for TV episodes. Bookmarks sync through your Jellyfin account between Android and Linux. Wake-on-LAN can wake your server, and watch stats show your viewing history, with exact times when the optional Playback Reporting plugin is installed. Watch party uses Jellyfin SyncPlay with chat and reactions; the optional Stagebrook Watch Party server plugin enables chat for non-admin users.

## Linux

Download [`stagebrook_1.0.0-71_all.deb`](downloads/stagebrook_1.0.0-71_all.deb) (~361 KB, 370,110 bytes) and install it with `sudo apt install ./stagebrook_1.0.0-71_all.deb`. SHA-256: `711a3beb36176ba7a934da2e178718aa0983e774cfe74d7606621c423835a28a`. See [linux.html](linux.html) for checksums, requirements, and features.

### Other Linux distros (AppImage)

Download [`Stagebrook-1.0.0-71-x86_64.AppImage`](https://github.com/devildog-8466/stagebrook/releases/download/linux-v1.0.0-71/Stagebrook-1.0.0-71-x86_64.AppImage) (~98 MB, 102,463,992 bytes). SHA-256: `9d03b73d1c19432a50b0b003d420ba127546228df1bfdbbc03226c68f883ef09`. Runs on most 64-bit (x86_64) Linux distributions with glibc 2.35 or newer. Tested on Ubuntu 22.04, Ubuntu 26.04, Arch, Fedora 45, and openSUSE Tumbleweed. It includes mpv, so no separate video player is needed. On Wayland, it runs through XWayland.

```sh
chmod +x Stagebrook-1.0.0-71-x86_64.AppImage
./Stagebrook-1.0.0-71-x86_64.AppImage
```

Running it directly requires FUSE and libfuse2. Without FUSE, run `./Stagebrook-1.0.0-71-x86_64.AppImage --appimage-extract-and-run`. The AppImage, the `.deb`, and their checksums are on the [1.0.0-71 Linux GitHub Release](https://github.com/devildog-8466/stagebrook/releases/tag/linux-v1.0.0-71).

**What's new in Linux 1.0.0-71:** Smart resume rewinds a little further the longer you have been away, and returning to a TV episode after 14 days or more shows a &quot;Previously on…&quot; recap. Bookmarks sync through your Jellyfin account between your phone and PC. If your server is asleep, Wake server sends a Wake-on-LAN signal and reconnects. Household stats shows this week, the last 30 days, watch streaks, top titles and a per-user breakdown, with exact watch times when the optional Jellyfin Playback Reporting plugin is installed. Watch party lets you watch together with chat and emoji reactions; the optional Stagebrook Watch Party server plugin enables chat for non-admin users.

**Previously in Linux 1.0.0-68:** Admin > Dashboard now has a live sessions panel that refreshes automatically. It shows Direct Play and Transcode details, lets administrators pause or stop playback or send a message, and shows server storage. Use the right-click menu or the Details ⋯ menu to refresh metadata, identify an item, or change its poster or backdrop. Approve Quick Connect sign-ins from the main menu. Open Intro Skipper Settings… from Admin > Plugins. Delete is now hidden unless the user is allowed to delete.

**Previously in Linux 1.0.0-67:** Favorite and watched/unwatched toggles now confirm that the server saved the change, try an alternate method if needed, and show an error if the change could not be saved. Internal changes also make the app more portable across Linux distributions. The 1.0.0-67 AppImage is now available for other 64-bit Linux distributions.

**Previously in Linux 1.0.0-66:** Sleep timer with Off, End of episode, and 15, 30, 45, 60, or 90 minutes. Audio fades out over 30 seconds before playback pauses. Open it with the Sleep button in the player or Sleep timer in the main menu. A new AppImage brings Stagebrook to other Linux distributions, and the sleep timer no longer incorrectly reports that it is not available while casting.

**Previously in Linux 1.0.0-64:** Dialogue boost with Off, Night (evens out loud and quiet) and Dialogue (brings speech forward, including the center channel on 5.1 sound), remembered for each show and movie. Available in the mpv player. About now credits Devil Dog AppWorks LLC.

## Features

- **Sign in & Quick Connect** — Enter a server address or tap Find on your network. Sign in with a password, or use a 6-digit Quick Connect code. Keep several users signed in.
- **Library browsing & trickplay** — Continue Watching, Next Up, filters, search, and movie or episode pages. Drag the seek bar to preview trickplay pictures from your server.
- **Gesture & segment-skip player** — Pinch to fill or fit, double-tap to skip, swipe for brightness and volume. Skip intro and credits from segments marked on your server.
- **Play on TV casting & remote** — Send a title to a TV running Stagebrook or another Jellyfin app that accepts casting. The phone becomes the remote.
- **Offline downloads & mobile data controls** — Download movies and episodes, pick a lower quality on mobile data, and choose whether downloads may use mobile data.
- **Zero ads, zero analytics** — No ads, no analytics, no tracking, and no crash reporting.

## Screenshots

Screenshots use Creative Commons Blender Open Movies: Charge, Sintel, and Tears of Steel.

<p>
  <img src="assets/01-library.png" alt="Library" width="180">
  <img src="assets/02-movie-detail.png" alt="Movie details" width="180">
  <img src="assets/03-settings.png" alt="Settings" width="180">
</p>
<p>
  <img src="assets/04-player.png" alt="Player" width="540">
</p>

Linux screenshots show Stagebrook 1.0.0-66 connected to the public Jellyfin demo server.

<p>
  <img src="assets/linux-home-web.webp" alt="Stagebrook 1.0.0-66 Home on Linux, connected to the Jellyfin demo server, showing Continue Watching and Favorites rows with Pioneer One, King Lear, Sahara, and other titles." width="400">
  <img src="assets/linux-player-web.webp" alt="Stagebrook 1.0.0-66 mpv player on Linux, connected to the Jellyfin demo server, playing the Blender film Caminandes: Gran Dillama, with playback controls and the Sleep and Dlg buttons visible." width="400">
</p>

## Good to know

- Stagebrook plays only media from **your own Jellyfin server**. It does not provide any media.
- Stagebrook is an independent app and is **not affiliated with the Jellyfin project**.
- Works with servers on your local network, including plain `http://` addresses, and with servers reachable over `https://`.

## Website

The project site is served from this repository with GitHub Pages: [devildog-8466.github.io/stagebrook](https://devildog-8466.github.io/stagebrook/).

© 2026 Devil Dog AppWorks LLC

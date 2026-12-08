<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/sonor-logo-on-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/sonor-logo-on-light.svg">
    <img alt="Sonor" src="assets/sonor-logo-on-light.svg" width="280">
  </picture>
</p>

<p align="center"><strong>Your music, from your own server.</strong></p>

<p align="center">
  <a href="https://sonor.fi"><img alt="Sonor on the desktop: the home page, with the now-playing panel open" src="assets/sonor-desktop.webp" width="800"></a>
</p>

Sonor is a music player for Navidrome and other Subsonic or OpenSubsonic servers, Jellyfin, Emby
and Plex. It runs on macOS, Windows, Linux, Android (with Android Auto), iPhone (with CarPlay) and
iPad. More at **[sonor.fi](https://sonor.fi)**.

It has offline downloads, playback on your other devices, casting to speakers and TVs, synced
lyrics, likes and ratings, gapless playback, CarPlay and Android Auto, Siri, scrobbling with a
switch, playlists and a queue, and radio from any song. With Plex there are no likes, no radio from
a song and no playing on your other devices.

With a discovery provider on your server (Octo, octo-fiesta or Aurral), Sonor also finds music you
don't have yet. [How music discovery works](https://sonor.fi/discover).

## Try the public beta

- **macOS, Windows, Linux and Android:** download from **[sonor.fi](https://sonor.fi)** or
  **[sonorhq/sonor › Releases](https://github.com/sonorhq/sonor/releases)**.
- **iPhone and iPad:** join the **[TestFlight beta](https://testflight.apple.com/join/4wTvkRjG)**.

Each beta expires 90 days after it is built, and the app points you to the newest one. To report a
bug or suggest something, [open an issue](https://github.com/sonorhq/sonor/issues).

## Repositories

- **[sonor](https://github.com/sonorhq/sonor):** public beta builds, and the LGPL source bundles
  for each release.
- **[sonor.fi](https://github.com/sonorhq/sonor.fi):** the website and the API behind
  `api.sonor.fi`. It's public so anyone can check what the update check records.

## Open-source components

Sonor's desktop apps include libmpv, FFmpeg and other libraries licensed under the GNU Lesser
General Public License. Sonor itself is not open source, but those libraries are separate files
inside the installed app, so you may swap them for your own builds of the same libraries.

Every release in **[sonorhq/sonor › Releases](https://github.com/sonorhq/sonor/releases)**
includes:

- the exact source code of those libraries;
- our patches;
- the build scripts;
- `README-REBUILD.txt`, with instructions to rebuild the libraries and replace them in an
  installed copy of Sonor.

To ask for the source in another form, [open an issue](https://github.com/sonorhq/sonor/issues).

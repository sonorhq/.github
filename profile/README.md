# Sonor

Sonor is a music player for the music server you already run: Subsonic and OpenSubsonic servers
(Navidrome, Gonic, Airsonic, Ampache, LMS and others), Jellyfin and Emby. It runs on macOS, Windows,
Linux, iOS (with CarPlay) and Android (with Android Auto). More at **[sonor.fi](https://sonor.fi)**.

## Try the public beta

- **macOS, Windows, Linux and Android:** download from **[sonor.fi](https://sonor.fi)** or
  **[sonorhq/sonor › Releases](https://github.com/sonorhq/sonor/releases)**.
- **iOS:** join the **[TestFlight beta](https://testflight.apple.com/join/4wTvkRjG)**.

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

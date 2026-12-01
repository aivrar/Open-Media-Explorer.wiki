# Open Media Explorer — User Wiki

This is the end-to-end guide for the Windows-native World Media application.
It covers version 0.1.22. Learn to install the app, browse ten public sources,
play your own files, use the built-in Browser tab, shape playback with the
ten-band equalizer and Visualizer, download or record media, and keep your data
when you update.

Online sources supply their own catalogs and streams. Their stations, channels,
episodes and archive records can change between visits.

![World Media Library with uniform filters and waveform player bar](<images/library.png>)

![Browser tab with Pinned Shortcuts and Web Favorites Dashboard](<images/browser-home.png>)

![World Media Tuner with the radio dial, station list, and live broadcast capsule](<images/tuner.png>)

![Bottom player bar with real audio waveform scrubber and LED sound meter](<images/player-waveform.png>)

## New in 0.1.22

- **Built-in Browser tab & Web integration:** Isolated WebView2 web view
  (`webview2_browser_data\`), **Web Favorites Dashboard** with Pinned Shortcuts
  and **Scan page**, **Shield** ad/tracker blocker, Windows WASAPI Process
  Loopback audio capture for **Visualizer** and LED sound meter, live 10-band
  **EQ**, and full **Web** sync across **Library → Favorites**, **Tuner → Web**,
  **Now Playing**, and the collapsible player bar.
- **Waveform scrubber, Live capsule & Touchpad volume:** 32 px audio waveform
  scrubber for local **Computer** files (real FFmpeg peaks) and remote
  on-demand media, matching 32 px **LIVE** broadcast capsule for live radio and
  TV, natural 2-finger touchpad volume scroll, and a cleaner top bar without
  duplicate branding.
- **Library, Computer & Settings:** Uniform **All / Radio / TV / Audio / Video**
  and **Sort** filters on **All Sources**, instant embedded artwork refresh on
  **Computer** rescan, Music Folders click/sidebar & view-memory fixes, and
  disposable disk cache controls in **Settings → Storage**.

[Release notes](https://github.com/aivrar/Open-Media-Explorer/blob/main/docs/RELEASE_NOTES_0.1.22.md) ·
[Full release history (v0.1.22 – v0.1.2)](Release-History) ·
[Using the application](Using-the-Application)

## Pages

- [Installation and portable data](Installation-and-Portable-Data) —
  packages, requirements, first launch, moving between drives, port settings.
- [Using the application](Using-the-Application) — Library, Favorites,
  My Playlists, Tuner, Computer, Now Playing, Browser, Settings, and Song log.
- [Sources and channels](Sources-and-Channels) — all ten public sources,
  pacing, caching, and provider boundaries.
- [Playback, EQ, downloads, and recording](Playback-EQ-Downloads-and-Recording) —
  waveform scrubber, LIVE capsule, Picture/Fit/Quality, ten-band EQ, downloads,
  and live recording.
- [Data, cache, and portability](Data-Cache-and-Portability) — directory
  map, Browser profile, disposable cache policy, backups, and safe updates.
- [Troubleshooting](Troubleshooting) — fixes for playback, catalog,
  Browser, Computer, and Visualizer issues.
- [Visualizer](Visualizer) — 103 audio-reactive scenes, effects, overlays,
  flash limiter, and processor budget.
- [Release history](Release-History) — highlights for every release from
  v0.1.22 back to v0.1.2.
- [Developer and release guide](Developer-and-Release-Guide) — repo
  layout, APIs, testing, packaging, and wiki publishing.
- [Architecture and runtime reference](Architecture-and-Runtime-Reference) —
  native launcher, relays, security boundaries, and single-instance locking.

## What the screens mean

- **Library** is the accumulating, searchable catalog. It keeps collected item
  identities in memory for the session; only the number of mounted DOM cards is
  limited for performance.
- **Tuner** follows what's playing. The dial tunes **Radio**, **TV**,
  **Music**, **Videos**, **Audiobooks**, and **Web**, with **★ My favorites**
  on each band. Playing video appears above the list on any band.
- **Computer** browses music, films, shows and audiobooks in folders you add.
  Open songs beside the music tiles, browse picture tiles in **Folders**,
  star your files and pick up an audiobook where you stopped.
- **Now Playing** shows what is playing (including active Browser sessions).
  **Surprise me** picks from enabled sources with a **Play for** timer and
  works during Computer playback.
- **Visualizer** shows pictures that move with the sound of whatever is
  playing, including live Browser audio via WASAPI loopback.
- **Browser** embeds an isolated WebView2 web view with Pinned Shortcuts, a
  categorized Web Favorites Dashboard, **Scan page** link collector, and
  **Shield** tracker blocking.
- **About** explains the public sources, privacy model, licenses, and bundled
  runtime notices, and credits the code the Visualizer borrows.

## Screenshots in this repository

These screenshots show the main views and settings:

- [All Sources with uniform filters and waveform player bar](<images/library.png>)
- [Favorites with categories and a station's details](<images/favorites.png>)
- [My Playlists and Add link](<images/my-playlists.png>)
- [Browser tab — Pinned Shortcuts and Web Favorites Dashboard](<images/browser-home.png>)
- [Tuner on the Web band with saved web stops](<images/tuner-web.png>)
- [Bottom player bar with audio waveform scrubber](<images/player-waveform.png>)
- [Video in the larger player](<images/video.png>)
- [Tuner with the radio dial, station list, and live capsule](<images/tuner.png>)
- [Tuner with a TV channel playing above the station list](<images/tuner-tv.png>)
- [Tuner on the Music band with the album stops](<images/tuner-music.png>)
- [Tuner on the Videos band with the film and episode stops](<images/tuner-videos.png>)
- [Computer Albums with the songs panel open](<images/computer-albums.png>)
- [Computer Folders with picture tiles](<images/computer-folders.png>)
- [Computer Videos showing Movies with posters](<images/computer-videos.png>)
- [A film playing beside its details in Computer](<images/computer-film.png>)
- [Computer Audiobooks with a book and its chapters](<images/computer-audiobooks.png>)
- [Picture panel with Fit and Quality](<images/picture-panel.png>)
- [Now Playing](<images/now-playing.png>)
- [Equalizer](<images/equalizer.png>)
- [Song log](<images/song-log.png>)
- [Settings](<images/settings.png>)
- [Visualizer settings panel: Effects](<images/visualizer-panel.png>)
- [Visualizer settings panel: Overlays](<images/visualizer-overlays.png>)
- [Visualizer: Black Hole](<images/visualizer-black-hole.jpg>)
- [Visualizer: Synthwave Grid](<images/visualizer-synthwave.jpg>)
- [Visualizer: Kleinian Group](<images/visualizer-kleinian.jpg>)
- [Visualizer: Hyperbolic Tiling](<images/visualizer-hyperbolic.jpg>)
- [Visualizer: Mandelbrot Deep with Stained Glass](<images/visualizer-stained-glass.jpg>)
- [Visualizer: Flow Field with Oil Paint](<images/visualizer-flow-field.jpg>)
- [Visualizer: Physarum](<images/visualizer-physarum.jpg>)
- [Visualizer: Aurora](<images/visualizer-aurora.jpg>)
- [Theme: Midnight · Blue](<images/theme-midnight.png>)
- [Theme: Forest · Green](<images/theme-forest.png>)
- [Theme: Ember · Orange](<images/theme-ember.png>)
- [Theme: Amethyst · Violet](<images/theme-amethyst.png>)

Short GIF demos:

- [The Tuner dial moving beside the station list, with tone knobs below](<images/demo-tuner.gif>)
- [Now Playing with the sound meter](<images/demo-now-playing.gif>)
- [The Visualizer in motion](<images/demo-visualizer.gif>)
- [A short tour of the app](<images/demo-tour.gif>)

Screenshots show a point-in-time provider result. Counts, logos, stream
availability, and status labels are live data and will not necessarily match a
later launch.

## Important operational truths

- There is no application cap that stops a Library source at 300 or 6,000
  items. The Library keeps the complete session catalog; `300` is the maximum
  number of cards mounted in one render window. Use **Show earlier items** and
  the normal scroll sentinel to move through a larger session.
- All enabled sources are scheduled through a shared fair queue, with one
  provider lane per source by default and stricter policies for providers that
  request pacing. A rate-limited or failed source retains its cursor and retries;
  it is not falsely marked complete.
- Playing media deliberately receives network/CPU priority. Catalog and
  artwork work continues at a reduced background rate, and returns to normal
  when playback stops. This is why thumbnails can arrive more slowly while a
  stream is active.
- A live stream is always an upstream dependency. The app can rotate through
  known candidates and recover HLS/DASH sessions, but it cannot make an offline
  broadcaster reliable.
- Favorites, settings, EQ curves, job history, cache records, logs, downloads,
  and optional FFmpeg tools have different storage locations. See [Data,
  cache, and portability](Data-Cache-and-Portability) before moving or
  cleaning an installation.

## Related repository documents

The wiki is the user-facing guide. The original engineering records remain
useful for implementation detail:

- [Provider endpoint and cache contract](https://github.com/aivrar/Open-Media-Explorer/blob/main/docs/PROVIDERS.md)
- [Windows build guide](https://github.com/aivrar/Open-Media-Explorer/blob/main/docs/BUILD_WINDOWS.md)
- [Repository file tree](https://github.com/aivrar/Open-Media-Explorer/blob/main/docs/FILE_TREE.md)
- [Release checklist](https://github.com/aivrar/Open-Media-Explorer/blob/main/docs/RELEASE_CHECKLIST.md)

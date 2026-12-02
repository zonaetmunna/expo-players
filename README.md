# Expo Players

An Expo / React Native playground that builds and compares two complete video players (`expo-video` and `react-native-video`) plus an `expo-audio` player, with HLS/DASH streaming, DRM, ads, Chromecast and offline downloads of MP4, HLS and DASH.

## Features

**App screens** (Expo Router: drawer + tabs)

- **Home**: pick a player to test.
- **Videos tab** (`expo-video`): sample catalog with category filters and per-platform support notes.
- **RN-Video tab** (`react-native-video`): its own catalog (progressive, streaming, DRM, ads, live, codec tests, edge cases), a "Downloads" filter, a downloaded badge on each card and an offline banner.
- **Audio tab** (`expo-audio`): MP3 / HLS / live radio with background playback and lock-screen controls.

**react-native-video player** (`packages/react-native-video`)

| Area | What is implemented |
| --- | --- |
| Playback | MP4, WebM, HLS, DASH, live streams; resume from last position (AsyncStorage) |
| Controls | Custom overlay with 3 skins (Default, Netflix-style, YouTube-style); settings sheet for speed, quality, aspect, audio track, subtitles, skin |
| Gestures | Double-tap seek, swipe seek, swipe volume and brightness (real device level), pinch zoom, long-press for 2x speed |
| Scrubbing | Sprite-sheet thumbnails on the scrubber |
| DRM | Widevine, PlayReady, ClearKey (Android) and FairPlay (iOS), with platform checks and readable error messages |
| Ads | Google IMA client-side ads: VAST, VMAP pre/mid/post-roll, skippable ads, ad pods |
| Casting | Chromecast session handling and remote control via `react-native-google-cast` |
| Background | Picture-in-Picture, background audio, notification controls |
| Downloads | Offline save for MP4/WebM/Ogg, HLS and DASH (see below) |

**expo-video player** (`packages/expo-video`): native controls, fullscreen, PiP, background playback, Chromecast button, the same gesture set, and a filmstrip of thumbnails generated with `generateThumbnailsAsync`.

**Offline downloads** (`packages/react-native-video/features/downloads`)

- Single-file download for progressive sources; a custom segmented downloader for HLS (`.m3u8`, including AES keys) and DASH (`.mpd`).
- Picks a rendition near a target height (720p by default), downloads segments with bounded concurrency (4 at a time), then rewrites the playlist / MPD to point at local files.
- Sidecar subtitles are downloaded too, so captions work offline.
- Disk-space guard (keeps at least 500 MB free before starting, 200 MB after), retry with exponential backoff and jitter, cancel and delete.
- Live and DRM sources are marked as not downloadable.

## How it works

```text
┌────────────────────────────────────────────────────────────┐
│ App screens (Expo Router)                                  │
│ Home · Videos tab · RN-Video tab · Audio tab · player pages│
└──────────────┬─────────────────────┬───────────────────────┬┘
               │ VideoItem           │ VideoItem             │ AudioItem
               ▼                     ▼                       ▼
┌───────────────────────┐ ┌───────────────────────────────┐ ┌──────────────┐
│ packages/expo-video   │ │ packages/react-native-video   │ │ packages/    │
│ VideoPlayer, gestures,│ │ VideoPlayer + core/ hooks     │ │ audio        │
│ filmstrip             │ │ features/: skins, gestures,   │ │ AudioPlayer  │
│                       │ │ drm, ads, cast, thumbnails,   │ │              │
│                       │ │ downloads                     │ │              │
└──────────┬────────────┘ └──────────────┬────────────────┘ └──────┬───────┘
           ▼                             ▼                         ▼
       expo-video               react-native-video             expo-audio
                                         │
                                         ▼
                     downloads manager ─▶ expo-file-system (app documents dir)
                                     └─▶ AsyncStorage (download registry)
```

When a video has finished downloading, the player swaps the remote URL for the local file (or local playlist) and uses the cached subtitles.

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | Expo SDK 54, React Native 0.81, React 19, TypeScript |
| Navigation | Expo Router 6 (drawer + bottom tabs, typed routes) |
| Media | `expo-video`, `react-native-video` 6, `expo-audio`, `react-native-google-cast` |
| Gestures / animation | `react-native-gesture-handler`, `react-native-reanimated` |
| Device control | `expo-brightness`, `react-native-volume-manager`, `expo-screen-orientation` |
| Storage / network | `expo-file-system`, AsyncStorage, `expo-network` |
| UI | NativeWind (Tailwind), NativeWindUI components, FlashList |
| Tooling | EAS Build / Update, Biome (lint + format), custom Expo config plugin |

## Key engineering decisions

- **Two players, kept separate.** The `expo-video` and `react-native-video` players live in their own packages with no shared imports, so each library's strengths and limits can be compared fairly. Both take the same kind of `VideoItem` source.
- **Feature modules around a thin player.** The react-native-video player is split into `core/` (events, snapshot state, errors, fullscreen, persistence) and `features/` (skins, gestures, DRM, ads, cast, downloads). DRM and ads mapping live in plain functions outside the component so they can be tested on their own.
- **Offline HLS/DASH without a paid SDK.** Instead of a native download SDK, the app parses manifests in TypeScript, downloads segments with `fetch` + `expo-file-system`, and writes the local manifest only after every segment succeeds, so a failed download never leaves a half-playable file. Same code on iOS and Android.
- **Platform bridges.** Cast, volume and brightness use `*.web.ts` stub files so Metro picks a no-op version on web where the native modules do not exist.
- **Config plugin for an upstream bug.** `plugins/withPipConfigChanges.js` adds `smallestScreenSize` to Android `configChanges` so entering Picture-in-Picture does not recreate the activity and crash the app.

## Project structure

```text
app/                      # Expo Router screens
├── (drawer)/             # Home + tabs: Videos, Audio, RN-Video
├── video/[id].tsx        # expo-video player page
├── video-rnv/[id].tsx    # react-native-video player page
└── audio/[id].tsx        # audio player page
packages/
├── expo-video/           # player, gestures, filmstrip
├── react-native-video/   # player, core/, features/ (downloads, drm, ads, cast, skins, gestures, ...)
├── audio/                # expo-audio player
└── docs/                 # feature boards for each player
data/                     # sample video and audio catalogs (public test streams)
plugins/                  # custom Expo config plugin
components/, theme/, lib/ # shared UI
```

## Getting started

Prerequisites: Node.js, an Android device/emulator or iOS simulator, and Xcode or Android Studio. The app uses native modules (`expo-dev-client`), so it does **not** run in Expo Go.

```bash
npm install
npm run android        # expo run:android (builds the native app)
npm run ios            # expo run:ios
npm start              # start Metro for an installed dev client
```

Cloud dev builds with EAS (needs an Expo account):

```bash
npm run build:dev:android   # or build:dev:ios
```

Lint and format: `npm run lint`, `npm run format`.

---

Built by Md. Zonaet Hossain Munna — [LinkedIn](https://www.linkedin.com/in/md-zonaet-hossain-munna-22b909216/)

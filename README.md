# 📡 Stream Sync

[![CI](https://github.com/git-blame-dev/stream-sync/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/git-blame-dev/stream-sync/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/git-blame-dev/stream-sync?label=release)](https://github.com/git-blame-dev/stream-sync/releases/latest)
![Linux x64](https://img.shields.io/badge/Linux-x64-2ea44f)
![Windows x64](https://img.shields.io/badge/Windows-x64-0078D4)

Show YouTube, TikTok, and Twitch chat and alerts in one OBS overlay. Follow all three streams from a private dock and choose what viewers see and hear.

![Stream Sync demo overlay showing YouTube, TikTok, and Twitch chat messages with a donation alert](demo.webp)

**Try the overlay locally.** From the repository root, use Bun 1.3.13 and Node.js 24 to run the synthetic preview.

```bash
bun install --frozen-lockfile
bun run gui:preview
```

Open the printed Overlay or Dock URL to watch chat and alerts move through the event pipeline. The preview runs without platform credentials or OBS. Press Ctrl+C to stop it.

## ✨ Features

- Combine chat and commands in a private OBS dock. Choose which events appear on viewer-facing overlays or trigger speech, alerts, and media.
- Show YouTube Super Chats, Twitch cheers and subscriptions, and TikTok gifts alongside viewer counts and funding goals.
- Configure each platform independently. The YouTube adapter uses `youtubei.js`, Twitch uses EventSub and Helix, and TikTok uses `tiktok-live-connector` with EulerStream signing.

## 🏗️ Architecture

```text
YouTube / TikTok / Twitch
        │
        ▼
Platform adapters and event normalizers
        │
        ▼
Notification, command, monetization, and viewer-count services
        │
        ├── OBS WebSocket outputs
        ├── Neural-TTS speech output
        ├── GUI / browser overlay transport
        └── logs and optional local data files
```

[Platform adapters](src/platforms/) normalize incoming events before they enter the display queue. A gift counts toward its goal when presentation starts. Muting an alert while it is queued keeps it out of the total. Viewer counts are polled independently of chat startup.

The local [React and Vite GUI](gui/) serves the dock and overlays. OBS WebSocket commands control named sources, and Neural TTS provides local speech playback.

## 🚀 Getting Started

Download the Linux x64 or Windows x64 archive from the [latest release](https://github.com/git-blame-dev/stream-sync/releases/latest). Extract it, copy the bundled `config.example.ini` to `config.ini` and `.env.example` to `.env`, then configure the platforms you use. Run `./stream-sync` or `.\stream-sync.exe` from that folder.

### Install from source

From the repository root, using the preview prerequisites above:

```bash
bun install --frozen-lockfile
cp config.example.ini config.ini
cp .env.example .env
```

Edit your local `config.ini` to enable integrations and GUI routes, and put credentials in `.env`. The defaults are in [config.example.ini](config.example.ini) and [.env.example](.env.example). Enable [obs-websocket](https://github.com/obsproject/obs-websocket) in OBS for WebSocket source control.

```bash
bun run build
bun run start
```

For chat overlays, enable `[gui] enableOverlay` and select [overlay.html](obs/overlay.html) as an OBS local browser source. For a private dock, enable `enableDock` under `[gui]` and load [dock.html](obs/dock.html) in an OBS Custom Browser Dock. Enable `enableOperator` to open the controls at `http://127.0.0.1:3399/operator` on the same computer. For speech, set `neuralTtsEndpoint` and the optional `neuralTtsCommand` launcher under `[obs]` in `config.ini`.

## ✅ Testing

```bash
bun --no-env-file run verify
```

The verification command runs lint, type checks, coverage tests, and the GUI build. For browser tests, install Chromium with `bun run playwright install --with-deps chromium`, then run `bun --no-env-file run test:browser`. They send synthetic events through the production GUI transport. CI packages release-relevant changes on `main` or on manual dispatch. Release publishing validates the extracted archives and generates SHA-256 checksums. [Test scripts](package.json) · [CI workflow](.github/workflows/ci.yml)

## 🧯 Troubleshooting

- **Missing events:** check the platform enable flag, account name, and credentials. Keep `.env`, token stores, and captured stream data private.
- **Missing OBS output:** check source names and the WebSocket password for named outputs. For browser overlays, enable the matching GUI route.
- **Missing gift animations:** check `TIKTOK_API_KEY`. A full animation cache can block new downloads while gift alerts continue to appear.

# Packages

Overview of the two player libraries in this monorepo, their capabilities, and guidance on when to use each.

## Summary

| | hls.js | rx-player |
|---|--------|-----------|
| **Version** | v1.6.15 | v4.4.0 |
| **Upstream** | [video-dev/hls.js](https://github.com/video-dev/hls.js) | [canalplus/rx-player](https://github.com/canalplus/rx-player) |
| **License** | Apache-2.0 | Apache-2.0 |
| **Primary protocol** | HLS (HTTP Live Streaming) | DASH, Microsoft Smooth Streaming |
| **Path** | `packages/hls.js` | `packages/rx-player` |
| **Language** | TypeScript / JavaScript | TypeScript |
| **Bundle tool** | Rollup | esbuild (custom scripts) |

## hls.js

**HTTP Live Streaming client** for browsers using Media Source Extensions.

### Key capabilities

- VOD and live HLS playlists (including low-latency HLS)
- MPEG-2 TS and fragmented MP4 (fMP4) containers
- Adaptive bitrate streaming with manual and automatic quality switching
- AES-128 and EME-based DRM (FairPlay, PlayReady, Widevine)
- CEA-608/708 captions and WebVTT subtitles
- Alternate audio renditions
- Interstitials and ad insertion support

### When to use

- Your content is delivered as **HLS** (`.m3u8` playlists)
- You need a lightweight, widely adopted HLS library
- Safari native HLS fallback is relevant for your target platforms

### Package entry points

```javascript
// ESM
import Hls from 'hls.js';

// CommonJS
const Hls = require('hls.js');
```

Built artifacts: `packages/hls.js/dist/hls.js`, `dist/hls.mjs`, `dist/hls.min.js`

### Further reading

- Local: [`packages/hls.js/README.md`](../packages/hls.js/README.md)
- API: [`packages/hls.js/docs/API.md`](../packages/hls.js/docs/API.md)
- Demo: run `npm run start --workspace=packages/hls.js`

---

## rx-player

**DASH and Smooth Streaming player** built for production streaming applications.

### Key capabilities

- DASH (static, dynamic/live, multi-period) and Smooth Streaming
- Encrypted Media Extensions (Widevine, PlayReady, FairPlay)
- Adaptive streaming with configurable ABR logic
- Subtitles (WebVTT, TTML, inband WebVTT), thumbnails, multi-audio
- Live edge management, time-shifting, and seek during reload
- Highly configurable via `loadVideo` options and player APIs
- Reactive architecture (RxJS-based internals)

### When to use

- Your content is **DASH** (`.mpd` manifests) or **Smooth Streaming** (`.ism`)
- You need fine-grained control over DRM, ABR, and error recovery
- You are building a production OTT application with complex streaming requirements

### Package entry points

```javascript
// ESM (recommended)
import RxPlayer from 'rx-player';

// CommonJS
const RxPlayer = require('rx-player');
```

Built artifacts: `packages/rx-player/dist/es2017/`, `dist/commonjs/`

### Further reading

- Local: [`packages/rx-player/README.md`](../packages/rx-player/README.md)
- Upstream docs: [developers.canal-plus.com/rx-player](https://developers.canal-plus.com/rx-player/)
- Demo: run `npm run start --workspace=packages/rx-player`

---

## Using Both Players

These libraries are complementary — they target different streaming protocols. A typical application might use:

- **hls.js** for HLS live/VOD endpoints
- **rx-player** for DASH/Smooth endpoints

They are developed independently within this monorepo and do not share runtime code. Integration at the application layer (e.g. a wrapper that selects the player based on manifest type) is the consumer's responsibility.

## Importing in Application Code

When referencing packages from within this monorepo during development:

```json
{
  "dependencies": {
    "hls.js": "file:../packages/hls.js",
    "rx-player": "file:../packages/rx-player"
  }
}
```

Or via npm workspaces if your app is added as a workspace member.

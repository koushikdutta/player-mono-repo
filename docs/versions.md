# Versions

Pinned package versions in this monorepo and links to upstream release information.

## Current Pins

| Package | Version | Monorepo path | Upstream tag |
|---------|---------|---------------|--------------|
| hls.js | **1.6.15** | `packages/hls.js` | [`v1.6.15`](https://github.com/video-dev/hls.js/releases/tag/v1.6.15) |
| rx-player | **4.4.0** | `packages/rx-player` | [`v4.4.0`](https://github.com/canalplus/rx-player/releases/tag/v4.4.0) |

Monorepo milestone tag: **`monorepo-v1.0.0`**

Verify locally:

```bash
# rx-player version (in package.json)
grep '"version"' packages/rx-player/package.json

# hls.js release (tagged, not always in package.json)
git describe --tags $(git log -1 --format=%H -- packages/hls.js) 2>/dev/null || git tag --contains HEAD -- packages/hls.js | grep v1.6.15
```

## Release Notes

### hls.js v1.6.15

Released: 2025-11-19

Highlights:

- Fixed PlayReady endianness conversion device discrepancy
- Fixed FairPlay Streaming key ID patching
- Interstitials fixes for asset-list reload and live start fallback
- Fixed end-of-stream stalls with empty/gap segments
- Fixed progressive loading issues for WebVTT subtitles

Full notes: https://github.com/video-dev/hls.js/releases/tag/v1.6.15

---

### rx-player v4.4.0

Released: 2025-09-25

Highlights:

- Added `getWallClockOffset` API for live position offset
- Added `disableAudioTrack` API
- Added `onAudioTracksNotPlayable` / `onVideoTracksNotPlayable` loadVideo options
- Implemented inband WebVTT (vtte/vttc)
- DRM improvements: key system info on EncryptedMediaError
- Subtitle, DASH multi-period, and Firefox PlayReady fixes

Full notes: [`packages/rx-player/CHANGELOG.md`](../packages/rx-player/CHANGELOG.md) (section `v4.4.0`)

Upstream: https://github.com/canalplus/rx-player/releases/tag/v4.4.0

---

## Version Matrix

| Monorepo tag | hls.js | rx-player | Date |
|--------------|--------|-----------|------|
| `monorepo-v1.0.0` | v1.6.15 | v4.4.0 | Initial import |

## Checking Out a Specific Version

To inspect the exact file tree at an upstream release:

```bash
git checkout v1.6.15 -- packages/hls.js    # restore hls.js to v1.6.15
git checkout v4.4.0 -- packages/rx-player  # restore rx-player to v4.4.0
```

To browse without modifying the working tree:

```bash
git show v1.6.15:packages/hls.js/package.json
git show v4.4.0:packages/rx-player/package.json
```

## Updating Versions

To bump either package to a newer upstream release, see [Upstream Sync](./upstream-sync.md).

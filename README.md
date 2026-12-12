# belfast client pack

The bundles the local CDN of [Belfast Chronicle](https://github.com/Narux722/belfast-chronicle) (single-player branch) serves to the official EN game client, and the local CDN's configuration. With this pack the client installed from its APK downloads, the first time it opens, the patched scripts and tables, the event screens recovered from older official asset lists and the art of each rotation: nothing is copied into the device by hand.

| | |
|---|---|
| Pack version | `v2026.12.3` |
| Game client | EN 9.4.82 (APK 9.4.3) |
| Bundles | 1169 (427 MB) |
| Rotations | 17 |
| Built for | belfast `76564db5`, rotation `r06` when built |

## Install

From the folder that holds belfast's `data` folder, with the tag of the belfast release you run:

```
git clone --depth 1 --branch v2026.12.3 https://github.com/Narux722/belfast-client-pack client-pack
```

The server finds `client-pack/local_cdn.json` by itself when the installation has no `data/EN/server/local_cdn.json` of its own. The whole procedure, from a PC with nothing to the game, is belfast's `INSTALL-CLIENT.md`.

## What is in it

| Path | What it is |
|---|---|
| `bundles/` | the bundles served instead of the official ones, and the ones the official lists don't have |
| `rotations/` | each rotation's own bundles and table rows; the server serves the running one |
| `mirror/` | the pinned version's hash lists and the group file of the basic download; while in use, the local CDN also keeps here what it relays from the official CDN (git ignores it) |
| `client-files/` | not in the repository: the place for the game's unpacked OBB, which gives the back-office its pictures (optional, see belfast's `INSTALL-CLIENT.md`) |
| `local_cdn.json` | the local CDN's configuration, paths relative to it |
| `PACK.json`, `SHA256SUMS` | what was built and each file's sum |
| `images/rotations/` | one image per rotation (its event pages in the game), shown in belfast's README |
| `images/captures/` | three sheets per rotation from a walkthrough of the game's Events tab: the tabs, where each entry leads, the event cards |

See [NOTICE.md](NOTICE.md).

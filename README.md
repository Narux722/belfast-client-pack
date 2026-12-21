# Belfast Chronicle client pack

The bundles the local CDN of [Belfast Chronicle](https://github.com/Narux722/belfast-chronicle) (single-player branch) serves to the official EN game, the game's icons for the server's admin panel, and the local CDN's configuration. The first time it is opened, the official game downloads from that server the patched scripts and tables, the event screens recovered from older official asset lists, the bundles this version of the official client ships broken, repaired, and the art of the running rotation: nothing is copied into the device by hand.

| | |
|---|---|
| Pack version | `v2026.12.10` |
| Game client | EN 9.4.85 (APK 9.4.3) |
| Bundles | 1,194 (468 MB) |
| Rotations | 18 |
| Built for | belfast `7d0487eb`, rotation `r13` when built |

## Install

From the folder that holds belfast's `data` folder, with the tag of the belfast release you run:

```
git clone --depth 1 --branch v2026.12.10 https://github.com/Narux722/belfast-client-pack client-pack
```

It is about 1 GB to download and 2 GB on disk. The server finds `client-pack/local_cdn.json` by itself when the installation has no `data/EN/server/local_cdn.json` of its own. The whole procedure, from a PC with nothing to the game, is in [INSTALL-CLIENT.md](https://github.com/Narux722/belfast-chronicle/blob/v2026.12.10/INSTALL-CLIENT.md).

## What is in it

| Path | What it is |
|---|---|
| `bundles/` | the bundles served instead of the official ones (patched, or repaired where the official client has them broken), and the ones the official lists don't have |
| `rotations/` | each rotation's own bundles and table rows; the server serves the running one |
| `mirror/` | the pinned version's hash lists, the group file of the basic download and five Juustagram pictures the official CDN doesn't have (`pic/`); while in use, the local CDN also keeps here what it relays from the official CDN (git ignores it) |
| `icons/` | the game's icons (25,558 files, 392 MB), as it ships them: the back-office's pictures, and a copy that stays when a later version of the game drops one |
| `local_cdn.json` | the local CDN's configuration, paths relative to it |
| `PACK.json`, `SHA256SUMS` | what was built and each file's sum |
| `images/rotations/` | one image per rotation (its event pages in the game), shown in Belfast Chronicle's README |
| `images/releases/` | the picture of a release's announcement |
| `images/captures/` | three sheets per rotation from a walkthrough of the game's Events tab with this pack: the tabs, where each entry leads, the event cards |

See [NOTICE.md](NOTICE.md).

# Belfast Chronicle client pack

The bundles the local CDN of [Belfast Chronicle](https://github.com/Narux722/belfast-chronicle) (single-player branch) serves to the official EN game, the game's icons for the server's admin panel, and the local CDN's configuration. The first time it is opened, the official game downloads from that server the patched scripts and tables, the event screens recovered from older official asset lists, the bundles this version of the official client ships broken, repaired, and the art of the running rotation: nothing is copied into the device by hand.

It goes with the `single-player` branch only. To play with the official game as it is, use the [`core`](https://github.com/Narux722/belfast-chronicle/tree/core) branch, which needs no pack.

| | |
|---|---|
| Pack version | `v2026.12.11` |
| Game client | EN 9.4.88 (APK 9.4.3) |
| Bundles | 2,284 (764 MB) |
| Rotations | 20 |
| Built for | belfast `1981a245`, rotation `r19` when built |

## Install

From the folder that holds belfast's `data` folder, with the tag of the belfast release you run:

```
git clone --depth 1 --branch v2026.12.11 https://github.com/Narux722/belfast-client-pack client-pack
```

It is about 1.5 GB to download and 3 GB on disk. The server finds `client-pack/local_cdn.json` by itself when the installation has no `data/EN/server/local_cdn.json` of its own. The whole procedure, from a PC with nothing to the game, is in [INSTALL-CLIENT.md](https://github.com/Narux722/belfast-chronicle/blob/v2026.12.11/INSTALL-CLIENT.md).

## What it changes in the game

| | |
|---|---|
| **Events** | the screens, banners, tabs and buttons of each period, many of them deleted from the game long ago; an entry in the Events bar for each event's maps, plazas and mini-games; several events with maps open at once |
| **Tables** | the game reads the server's dates, prices, limits and rates, and doesn't let you in without them: it never shows one thing while the server does another |
| **Shop** | no payment is ever sent to a store; what is free says FREE |
| **Battle** | a speed button (x1, x2, x4), and repairs of fights that froze in the official client |
| **Less waiting** | the text of the stories at once, menus without artificial pauses, the prizes of repeated sorties shown all at once |
| **Mini-games** | the emulator's keyboard works in them; the notes of the music games move without jumps |
| **Repairs** | what the official 9.4.88 ships broken: furniture and scenes of Private Quarters, April Fools' Bulins, pages of old events |
| **English** | the game's own login panel and texts that old screens still had in Chinese or Japanese |
| **Clock** | the main screen can show the time of your own city |
| **Dorm** | the screens of the one-player dorm, which show only when the server has it on (`dorm_plus.json`, off as it comes) |

Everything that is a choice is made in the server's files: the pack has no options of its own.

## What is in it

| Path | What it is |
|---|---|
| `bundles/` | the bundles served instead of the official ones (patched, or repaired where the official client has them broken), and the ones the official lists don't have |
| `rotations/` | each rotation's own bundles and table rows; the server serves the running one |
| `mirror/` | the pinned version's hash lists, the group file of the basic download and five Juustagram pictures the official CDN doesn't have (`pic/`); while in use, the local CDN also keeps here what it relays from the official CDN (git ignores it) |
| `icons/` | the game's icons (25,630 files, 397 MB), as it ships them: the back-office's pictures, and a copy that stays when a later version of the game drops one |
| `local_cdn.json` | the local CDN's configuration, paths relative to it |
| `PACK.json`, `SHA256SUMS` | what was built and each file's sum |
| `images/rotations/` | one image per rotation (its event pages in the game), shown in Belfast Chronicle's README |
| `images/releases/` | the picture of a release's announcement |
| `images/captures/` | three sheets per rotation from a walkthrough of the game's Events tab with this pack: the tabs, where each entry leads, the event cards |

See [NOTICE.md](NOTICE.md).

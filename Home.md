# OpenMP-Plus Wiki

OpenMP-Plus is an open.mp-focused modernization branch of the archived SA-MP+
project.

The current default architecture is native open.mp transport: the server side is
`omp-plus.dll` loaded as an open.mp component, and the client ASI sends custom
RPC `220` through the game's existing RakClient connection. The old
`server_port + 1` side-channel remains in the tree only as a legacy fallback.

This wiki documents the current Windows build, install layout, PAWN API, safe
ASI behavior, demo filterscripts, build process, release policy,
troubleshooting workflow, and porting roadmap.

## Current Project State

| Area | Status |
| --- | --- |
| Native open.mp component | `components/omp-plus.dll` |
| Legacy plugin fallback | `plugins/sampp_server.dll`, fallback only |
| Client ASI | `sampp_client.asi`, native RakClient transport by default |
| Extra UDP port | Not required in native mode |
| Linux server binary | Not shipped yet |
| Target ImGui overlay | Verified narrow feature subset |
| Target input capture | Verified narrow feature subset |
| Native compatibility handshake | RPC `220` |
| HUD component toggles | Verified safe feature subset |
| Keybind callbacks | Verified safe feature subset |
| Demo filterscripts | Smoke, item pickup, TextDraw menu, and Target UI demos |

## First Links

- [[Quick Start]]
- [[Installation]]
- [[Architecture]]
- [[Configuration]]
- [[PAWN API]]
- [[Keybind Callbacks]]
- [[Target UI]]
- [[HUD RPCs]]
- [[Example Filterscripts]]
- [[Build From Source]]
- [[Troubleshooting]]
- [[Release Packaging]]
- [[Safety and Porting Policy]]
- [[Roadmap]]
- [[FAQ]]

## Install Summary

Server side:

```text
<openmp-server>/components/omp-plus.dll
<openmp-server>/qawno/include/sampp.inc
<openmp-server>/filterscripts/*.amx   optional demos
```

Client side:

```text
<gta-sa>/sampp_client.asi
<gta-sa>/<ASI loader DLLs if not already installed>
```

Use matching server and client artifacts from the same build or release. A new
ASI with an old server component, or the opposite, can leave
`IsUsingSAMPP(playerid)` at `0`.

## What Is Safe Mode?

The default `sampp_client.asi` is intentionally limited. It uses the existing
game RakClient connection, handles a small set of direct RPC features, polls
keyboard state with WinAPI for simple keybind callbacks, and enables a narrow
Direct3D/DirectInput path for the verified Target UI.

It does not install the archived broad hook bundle. That tradeoff matters: the
port is designed to expand one verified feature group at a time instead of
shipping the original full-hook client and risking crashes on GTA SA 1.0 US or
open.mp clients.

## Verified Live Tests

The safe feature subset targets GTA SA 1.0 US with the open.mp/SA-MP compatible
client.

Verified:

- `/sampp` reports `IsUsingSAMPP=1`.
- Native transport uses RPC `220` on the existing game connection.
- No `7778` side-channel port is required in native mode.
- HUD money, ammo, weapon icon, minimap and related components can be toggled.
- `B` triggers `action=money`.
- `F2` triggers `action=help`.
- `E` triggers `action=item_pickup` in the item demo.
- `M` triggers `action=menu_toggle` in the TextDraw menu demo.
- `/targetveh` spawns an Admiral target demo vehicle.
- Target UI shows a named prompt, opens with `ALT`, and returns validated
  `targetid + optionid` selections to PAWN.

## Repository Layout

```text
Build/
  sampp.inc
  Release/
    omp-plus.dll
    sampp_client.asi
    sampp_server.dll       legacy fallback only
Client/
Common/
components/
  omp-plus/
Include/
Server/                    legacy fallback plugin source
ThirdParty/
  openmp-sdk/
  openmp-network/
examples/
  filterscripts/
client-package/
docs/
OPENMP_PORT.md
README.md
```

## Support Boundary

Use the current Windows binaries for Windows testing. Do not publish Linux builds
until a fresh 32-bit Linux build is produced and smoke-tested. Do not present the
old archived installer or stale `.so` artifact as current.

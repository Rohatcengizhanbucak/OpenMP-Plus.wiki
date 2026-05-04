# OpenMP-Plus Wiki

OpenMP-Plus is an open.mp-focused modernization branch of the archived SA-MP+ project.
It keeps the original SA-MP+ side-channel idea, makes the server plugin load under open.mp,
and re-enables client features in a conservative safe-client mode.

This wiki documents the current Windows build, PAWN API, safe ASI behavior, demo filterscripts,
build process, release policy, troubleshooting workflow, and porting roadmap.

## Current Project State

| Area | Status |
| --- | --- |
| open.mp server plugin | Windows DLL shipped and tested |
| Client ASI | Safe Windows ASI shipped and tested |
| Linux server binary | Not shipped yet |
| Direct3D hooks | Not enabled in safe ASI |
| DirectInput hooks | Not enabled in safe ASI |
| Side-channel handshake | Verified |
| HUD component toggles | Verified |
| Keybind callbacks | Verified |
| Demo filterscripts | Smoke, item pickup, and TextDraw menu demos |

## First Links

- [[Quick Start]]
- [[Installation]]
- [[Architecture]]
- [[Configuration]]
- [[PAWN API]]
- [[Keybind Callbacks]]
- [[HUD RPCs]]
- [[Example Filterscripts]]
- [[Build From Source]]
- [[Troubleshooting]]
- [[Release Packaging]]
- [[Safety and Porting Policy]]
- [[Roadmap]]
- [[FAQ]]

## What Is Safe Mode?

The default `sampp_client.asi` is intentionally limited. It connects to the SA-MP+ side-channel,
handles a small set of direct RPC features, and polls keyboard state with WinAPI for keybind callbacks.
It does not install the archived Direct3D or DirectInput hook bundle.

That tradeoff matters: the port is designed to be expanded one verified feature group at a time,
instead of shipping the original full-hook client and risking crashes on GTA SA 1.0 US or open.mp clients.

## Verified Live Tests

The current build has been tested with GTA SA 1.0 US and an open.mp 0.3DL client.

Verified:

- `/sampp` reports `IsUsingSAMPP=1`.
- Side-channel listens on `server_port + 1`.
- HUD money, ammo, weapon icon, minimap and related components can be toggled.
- `B` triggers `action=money`.
- `F2` triggers `action=help`.
- `E` triggers `action=item_pickup` in the item demo.
- `M` triggers `action=menu_toggle` in the TextDraw menu demo.

## Repository Layout

```text
Build/
  sampp.inc
  Release/
    sampp_client.asi
    sampp_server.dll
Client/
Common/
Include/
Server/
examples/
  filterscripts/
    sampp_smoketest.pwn
    sampp_itemdemo.pwn
    sampp_menudemo.pwn
client-package/
OPENMP_PORT.md
README.md
```

## Support Boundary

Use the current Windows binaries for Windows testing. Do not publish Linux builds until a fresh 32-bit
Linux build is produced and smoke-tested. Do not present the old archived installer or stale `.so`
artifact as current.

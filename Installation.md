# Installation

OpenMP-Plus has two parts:

- A server plugin loaded by open.mp as a legacy plugin.
- A client ASI loaded by GTA San Andreas through an ASI loader.

Both sides are required for client-side RPC features. The server plugin can still load without the ASI,
but player-specific features only work when `IsUsingSAMPP(playerid)` is true.

## Server Installation

Copy the plugin:

```text
Build/Release/sampp_server.dll
```

to:

```text
<openmp-server>/plugins/sampp_server.dll
```

Copy the include:

```text
Build/sampp.inc
```

to your PAWN include folder, for example:

```text
<openmp-server>/qawno/include/sampp.inc
```

Add the plugin to `config.json`:

```json
"pawn": {
  "legacy_plugins": [
    "sampp_server"
  ]
}
```

## Client Installation

Install an ASI loader first. Then copy:

```text
Build/Release/sampp_client.asi
```

next to:

```text
gta_sa.exe
```

Start the game and join the server. The safe ASI will connect to the side-channel port.

## Side-Channel Port

OpenMP-Plus uses:

```text
SA-MP+ port = game server port + 1
```

Examples:

| Game port | SA-MP+ port |
| --- | --- |
| 7777 | 7778 |
| 7778 | 7779 |
| 8800 | 8801 |

Make sure the side-channel port is not blocked by a firewall and is not used by another process.

## Demo Installation

Copy compiled demo filterscripts:

```text
examples/filterscripts/sampp_smoketest.amx
examples/filterscripts/sampp_itemdemo.amx
examples/filterscripts/sampp_menudemo.amx
```

to:

```text
<openmp-server>/filterscripts/
```

Then add:

```json
"pawn": {
  "side_scripts": [
    "filterscripts/sampp_smoketest",
    "filterscripts/sampp_itemdemo",
    "filterscripts/sampp_menudemo"
  ]
}
```

## Windows Status

The Windows release binaries are the current supported test target:

```text
Build/Release/sampp_server.dll
Build/Release/sampp_client.asi
```

## Linux Status

Linux binaries are not currently shipped as release artifacts. The old archived `.so` was removed
because it was stale and did not contain the current open.mp config or keybind changes.

Do not publish a Linux release until:

- It is rebuilt from current source.
- It uses a 32-bit Linux toolchain compatible with open.mp.
- It passes the smoke tests.

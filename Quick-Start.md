# Quick Start

This page gets a local open.mp server running with OpenMP-Plus, the safe client ASI,
and the demo filterscripts.

## Requirements

- GTA San Andreas 1.0 US.
- open.mp client or compatible 0.3DL client setup.
- An ASI loader installed in the GTA San Andreas folder.
- Windows open.mp server package.
- `sampp_server.dll`.
- `sampp_client.asi`.
- `sampp.inc` in your PAWN include path.

## Server Setup

Copy:

```text
Build/Release/sampp_server.dll
```

to:

```text
<openmp-server>/plugins/sampp_server.dll
```

Then add the legacy plugin:

```json
"pawn": {
  "legacy_plugins": [
    "sampp_server"
  ]
}
```

## Client Setup

Copy:

```text
Build/Release/sampp_client.asi
```

next to:

```text
gta_sa.exe
```

The safe ASI connects to the OpenMP-Plus side-channel after the game connects to the server.

## Demo Filterscripts

Copy any demo `.amx` files you want to run:

```text
examples/filterscripts/sampp_smoketest.amx
examples/filterscripts/sampp_itemdemo.amx
examples/filterscripts/sampp_menudemo.amx
```

to:

```text
<openmp-server>/filterscripts/
```

Then add them:

```json
"pawn": {
  "side_scripts": [
    "filterscripts/sampp_smoketest",
    "filterscripts/sampp_itemdemo",
    "filterscripts/sampp_menudemo"
  ]
}
```

## First In-Game Test

Join the server and run:

```text
/sampp
```

Expected:

```text
[SA-MP+] Native check: IsUsingSAMPP=1
[SA-MP+] Handshake OK.
```

Then test the keybind demos:

```text
/itemadd
```

Press `E` near the Water Bottle item.

Press `M` to open and close the TextDraw demo menu.

## Restart Rule

open.mp does not automatically reload changed `.amx` files or changed `config.json`.
After changing a filterscript or config entry, restart the server process.

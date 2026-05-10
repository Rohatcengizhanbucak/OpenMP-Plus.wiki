# Quick Start

This page gets a local open.mp server running with the native OpenMP-Plus
component, the safe client ASI, and the demo filterscripts.

## Requirements

- GTA San Andreas 1.0 US.
- open.mp client or compatible SA-MP/open.mp setup.
- An ASI loader installed in the GTA San Andreas folder.
- Windows open.mp server package.
- `Build/Release/omp-plus.dll`.
- `Build/Release/sampp_client.asi`.
- `Build/sampp.inc` in your PAWN include path when compiling scripts.

## Server Setup

Copy:

```text
Build/Release/omp-plus.dll
```

to:

```text
<openmp-server>/components/omp-plus.dll
```

Do not add a top-level `components` list containing only `omp-plus`. Copying the
DLL into `components` is the recommended native install.

## Client Setup

Copy:

```text
Build/Release/sampp_client.asi
```

next to the launched:

```text
gta_sa.exe
```

If ASI plugins do not already load from that GTA folder, install an ASI loader
there as well. The safe ASI uses the existing game RakClient connection and does
not open a second UDP connection.

## Demo Filterscripts

Copy any demo `.amx` files you want to run:

```text
examples/filterscripts/sampp_smoketest.amx
examples/filterscripts/sampp_itemdemo.amx
examples/filterscripts/sampp_menudemo.amx
examples/filterscripts/sampp_targetdemo.amx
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
    "filterscripts/sampp_menudemo",
    "filterscripts/sampp_targetdemo"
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
[SA-MP+] Client compatibility handshake OK.
```

Then test the keybind demos:

```text
/itemadd
```

Press `E` near the Water Bottle item.

Press `M` to open and close the TextDraw demo menu.

Test the Target UI demo:

```text
/targetveh
```

Move close to the spawned Admiral, look at it, press `ALT` once, then select a
target option.

## Restart Rule

open.mp does not automatically reload changed `.amx` files or changed
`config.json`. After changing a filterscript or config entry, restart the server
process.

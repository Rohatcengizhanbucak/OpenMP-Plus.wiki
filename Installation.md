# Installation

OpenMP-Plus has two runtime halves:

- A server component loaded by open.mp from `components/omp-plus.dll`.
- A client ASI loaded by GTA San Andreas through an ASI loader.

Both sides are required for client-side RPC features. The server can run without
the ASI installed on every player, but player-specific features only work when
`IsUsingSAMPP(playerid)` is true.

Install the server component and client ASI from the same build or release.

## Server Installation

Copy the native component:

```text
Build/Release/omp-plus.dll
```

to:

```text
<openmp-server>/components/omp-plus.dll
```

Copy the include:

```text
Build/sampp.inc
```

to your PAWN include folder, for example:

```text
<openmp-server>/qawno/include/sampp.inc
```

Do not add a top-level `components` list containing only `omp-plus`:

```json
"components": [
  "omp-plus"
]
```

On some open.mp packages that replaces the default component set and prevents
the Pawn component from loading. The recommended install is to copy
`omp-plus.dll` into `components` and leave the top-level `components` key absent.

If your server intentionally uses a complete explicit top-level `components`
list, add `omp-plus` to that full list without removing the other required
components.

## Client Installation

Install an ASI loader first if your GTA folder does not already load ASI
plugins. Common loader layouts include `vorbisFile.dll` plus
`vorbisHooked.dll`, or a proxy such as `dinput8.dll` or `version.dll`.

Then copy:

```text
Build/Release/sampp_client.asi
```

next to the launched:

```text
gta_sa.exe
```

If you have multiple GTA folders or use a launcher, copy the ASI into the exact
GTA San Andreas folder that starts the game session.

## Native Network Port

Native mode uses the existing open.mp game connection. It does not require:

- Opening UDP `7778` when the game port is `7777`.
- Running `sampp_server.dll` as a legacy plugin.
- Passing `-sampp_legacy_sidechannel` to the client.

## Demo Installation

Copy compiled demo filterscripts:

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

Then add:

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

## Expected Result

Server log:

```text
[OpenMP-Plus] Native INetwork transport loaded on RPC 220.
```

Client log in the GTA folder:

```text
Starting native open.mp RakClient mode
Native RakClient transport registered RPC 220
```

In-game:

```text
/sampp
IsUsingSAMPP=1
```

## Legacy Fallback

Legacy side-channel mode is only for old behavior testing. In that mode copy
`Build/Release/sampp_server.dll` to `plugins` and add:

```json
"pawn": {
  "legacy_plugins": [
    "sampp_server"
  ]
}
```

The legacy fallback opens the old `server_port + 1` side-channel. Do not use it
for the native open.mp component path.

## Linux Status

Linux binaries are not currently shipped as release artifacts. The old archived
`.so` was removed because it was stale.

Do not publish a Linux release until:

- It is rebuilt from current source.
- It uses a 32-bit Linux toolchain compatible with open.mp.
- It passes the smoke tests.

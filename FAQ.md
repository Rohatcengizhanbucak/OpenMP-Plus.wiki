# FAQ

## Is OpenMP-Plus feature-complete with original SA-MP+?

No. It is a conservative open.mp port. Some old API is still declared for
compatibility, but only a safe subset is verified.

## Do I need the ASI?

Yes, for client-side features. The server component can load without it, but
`IsUsingSAMPP(playerid)` will be false and client RPCs will not affect that
player.

## What must be installed on the server?

Native mode:

```text
components/omp-plus.dll
qawno/include/sampp.inc
filterscripts/*.amx   optional demos
```

Do not install `sampp_server.dll` unless you are explicitly testing legacy
side-channel fallback mode.

## What must be installed on the client?

Client side:

```text
sampp_client.asi
ASI loader files, if the GTA folder does not already load ASI plugins
```

The ASI must be next to the `gta_sa.exe` that actually launches.

## Which GTA SA version is tested?

GTA SA 1.0 US.

## Which server platform is targeted?

open.mp native component mode is the target. Legacy plugin mode is fallback only.

## Why is there no installer?

The old installer targeted the archived project and could install outdated or
unsafe files. Current releases should use explicit zip packaging until a new
safe installer is created.

## Why is Linux not shipped?

The old Linux `.so` was stale. A Linux binary should not be shipped until rebuilt
from current source and tested with open.mp.

## Do I need to open port 7778?

No, not in native mode. Native mode uses the existing game connection. Port
`server_port + 1` is only for the legacy side-channel fallback.

## Can multiple filterscripts use keybind callbacks?

Yes. Use unique action strings and filter callbacks carefully.

## Why did my keybind stop working?

Another script may have called `SAMPP_ClearKeyBinds`. Prefer `SAMPP_UnbindKey`
for individual keys.

## Does the safe ASI hook DirectInput?

Simple keybind callbacks use WinAPI keyboard polling. Target UI uses a narrow
input capture path so the ImGui menu can receive mouse and keyboard focus. The
old broad DirectInput hook bundle is not enabled.

## Does the safe ASI hook Direct3D?

Target UI uses a narrow Direct3D9 ImGui overlay. The old broad Direct3D hook
bundle is not enabled.

## How does Target UI decide what I am looking at?

It does not decide on the client. PAWN/server code decides what context is
valid, sends a target title and options, and validates the selected option again
on the server. See [[Target UI]].

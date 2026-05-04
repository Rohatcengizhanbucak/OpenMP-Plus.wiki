# FAQ

## Is OpenMP-Plus feature-complete with original SA-MP+?

No. It is a conservative open.mp port. Some old API is still declared for compatibility, but only a safe
subset is verified.

## Do I need the ASI?

Yes, for client-side features. The server plugin can load without it, but `IsUsingSAMPP(playerid)` will be
false and client RPCs will not affect that player.

## Which GTA SA version is tested?

GTA SA 1.0 US.

## Which server platform is targeted?

open.mp with legacy plugin support.

## Why is there no installer?

The old installer targeted the archived project and could install outdated or unsafe files. Current releases
should use explicit zip packaging until a new safe installer is created.

## Why is Linux not shipped?

The old Linux `.so` was stale. A Linux binary should not be shipped until rebuilt from current source and
tested with open.mp.

## Why does the side-channel use port 7778?

If the game server uses port `7777`, OpenMP-Plus uses `server_port + 1`, which is `7778`.

## Can multiple filterscripts use keybind callbacks?

Yes. Use unique action strings and filter callbacks carefully.

## Why did my keybind stop working?

Another script may have called `SAMPP_ClearKeyBinds`. Prefer `SAMPP_UnbindKey` for individual keys.

## Does the safe ASI hook DirectInput?

No. The current safe keybind implementation uses WinAPI keyboard polling.

## Does the safe ASI hook Direct3D?

No. D3D overlay and full hook features are future opt-in work, not the default current client.

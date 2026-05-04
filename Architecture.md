# Architecture

OpenMP-Plus keeps the original SA-MP+ idea: the server plugin opens a secondary side-channel
and the client ASI connects to it after joining the game server.

The open.mp server still owns gameplay. The ASI only handles supported client-side RPC features.

## High-Level Flow

```mermaid
flowchart LR
  P["PAWN script"] --> N["sampp_server.dll natives"]
  N --> S["SA-MP+ side-channel server"]
  S --> C["sampp_client.asi"]
  C --> G["GTA SA client memory / WinAPI polling"]
  C --> S
  S --> CB["PAWN callbacks"]
  CB --> P
```

## Components

| Component | Role |
| --- | --- |
| `sampp_server.dll` | open.mp legacy plugin, natives, side-channel listener |
| `sampp_client.asi` | safe client plugin loaded by GTA SA |
| `sampp.inc` | PAWN API declarations and callback glue |
| `examples/filterscripts` | working demos and smoke tests |

## Server Plugin

The server plugin:

- Loads as an open.mp legacy plugin.
- Reads `config.json` and legacy `server.cfg` values.
- Opens a side-channel on `server_port + 1`.
- Tracks which players have a matching ASI connection.
- Exposes PAWN natives such as `IsUsingSAMPP`, `ToggleHUDComponentForPlayer`, and `SAMPP_BindKey`.
- Calls PAWN callbacks such as `OnPlayerSAMPPJoin` and `OnPlayerSAMPPKey`.

## Client ASI

The safe ASI:

- Loads through an ASI loader.
- Connects to the side-channel.
- Avoids Direct3D hooks.
- Avoids DirectInput hooks.
- Uses WinAPI polling for safe keybind callbacks.
- Handles the currently enabled RPC groups.

## Side-Channel Matching

The current model maps a game player to a side-channel connection based on connection information.
This works for local and simple server setups, but multi-player environments with many players behind
the same public IP should be tested carefully.

This is a known future hardening area.

## Safe Mode Philosophy

The archived SA-MP+ client used a broad hook bundle. OpenMP-Plus does not ship that as the default
client path. Instead:

1. Keep connection and callback plumbing stable.
2. Enable one low-risk RPC group.
3. Add a smoke test.
4. Validate in-game.
5. Document the behavior.
6. Only then move to the next RPC group.

## Current Safe RPC Groups

| Group | Status |
| --- | --- |
| Side-channel handshake | Verified |
| `IsUsingSAMPP` detection | Verified |
| HUD component toggles | Verified |
| Keybind callbacks | Verified |
| Full D3D overlay hooks | Not enabled |
| Full DirectInput hooks | Not enabled |
| Checkpoint internals | Not enabled |

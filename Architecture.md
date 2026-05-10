# Architecture

OpenMP-Plus now targets the native open.mp RakServer / `INetwork` pipeline.
The server component does not create a second RakPeer or require a second UDP
port in normal native mode.

The open.mp server still owns gameplay. The ASI only handles supported
client-side RPC features.

## High-Level Flow

```mermaid
flowchart LR
  P["PAWN script"] --> N["omp-plus component natives"]
  N --> O["open.mp INetwork / RakServer"]
  O --> C["existing player RakClient connection"]
  C --> A["sampp_client.asi"]
  A --> G["GTA SA client memory / WinAPI polling / narrow UI hooks"]
  A --> C
  C --> O
  O --> CB["PAWN callbacks"]
  CB --> P
```

## Components

| Component | Role |
| --- | --- |
| `omp-plus.dll` | open.mp component, native RPC handler, PAWN bridge |
| `sampp_client.asi` | safe client plugin loaded by GTA SA |
| `sampp.inc` | PAWN API declarations and callback glue |
| `sampp_server.dll` | legacy side-channel fallback plugin only |
| `examples/filterscripts` | working demos and smoke tests |

## Native Server Component

The server component:

- Loads from the open.mp `components` directory.
- Registers a per-RPC handler for OpenMP-Plus RPC `220`.
- Sends client RPCs through the existing open.mp player connection.
- Tracks per-player native handshake state.
- Exposes PAWN natives such as `IsUsingSAMPP`, `IsUsingOMPPlus`,
  `ToggleHUDComponentForPlayer`, `SAMPP_BindKey`, and `SAMPP_TargetBegin`.
- Calls PAWN callbacks such as `OnPlayerSAMPPJoin`,
  `OnPlayerOMPPlusReady`, `OnPlayerSAMPPKey`, and
  `OnPlayerOMPPlusTargetSelect`.

## Client ASI

The safe ASI:

- Loads through an ASI loader.
- Resolves the game's existing RakClient interface.
- Registers OpenMP-Plus RPC `220`.
- Uses WinAPI polling for simple keybind callbacks.
- Uses a narrow Direct3D9 ImGui overlay for the verified Target UI.
- Uses narrow input capture for the verified Target UI.
- Avoids the archived broad Direct3D and DirectInput hook bundle.
- Handles the currently enabled RPC groups.

## Legacy Fallback

The old SA-MP+ side-channel still exists only as a fallback. In that mode:

- `sampp_server.dll` loads as a legacy plugin.
- The server opens `server_port + 1`.
- The client must be launched with `-sampp_legacy_sidechannel`.
- Player matching is separate from the normal open.mp player connection.

This is not the target architecture.

## Safe Mode Philosophy

The archived SA-MP+ client used a broad hook bundle. OpenMP-Plus does not ship
that as the default client path. Instead:

1. Keep native connection and callback plumbing stable.
2. Enable one low-risk RPC group.
3. Add a smoke test.
4. Validate in-game.
5. Document the behavior.
6. Only then move to the next RPC group.

## Current Safe RPC Groups

| Group | Status |
| --- | --- |
| Native compatibility handshake | Verified |
| `IsUsingSAMPP` / `IsUsingOMPPlus` detection | Verified |
| HUD component toggles | Verified |
| Keybind callbacks | Verified |
| Target UI prompt/menu | Verified |
| Target UI input capture | Verified |
| Full archived D3D hook bundle | Not enabled |
| Full archived DirectInput hook bundle | Not enabled |
| Checkpoint internals | Not enabled |

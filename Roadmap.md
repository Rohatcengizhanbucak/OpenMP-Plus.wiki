# Roadmap

This roadmap is ordered for stability. It avoids enabling high-risk archived
behavior before the native component, safe client, and protocol are mature.

## Phase 1: Native Foundation

Status: mostly complete.

- open.mp native component loading.
- Native RPC `220` over the existing game connection.
- Safe ASI native RakClient transport.
- `IsUsingSAMPP` compatibility native.
- `IsUsingOMPPlus` native.
- HUD component toggles.
- Keybind callbacks.
- Target UI prompt/menu.
- Smoke, item, TextDraw menu, and Target UI demos.

## Phase 2: Install and Diagnostics

Recommended next milestone.

Add:

- Clear version/capability log lines.
- `/samppdebug` example command.
- Last native RPC time.
- Bound key count.
- Client protocol version display.

Why:

- Scripts can gracefully fall back.
- Future clients can support different feature sets.
- Debugging old DLL/old ASI mismatches becomes much easier.

## Phase 3: Capability API

Add per-player feature discovery:

```pawn
GetPlayerOMPPlusVersion(playerid, version[], size);
OMPPlus_HasFeature(playerid, featureid);
GetPlayerOMPPlusClientInfo(playerid, info[], size);
```

Keep old SA-MP+ names as compatibility aliases where practical.

## Phase 4: Keybind Improvements

Add:

- Hold callbacks.
- Repeat suppression.
- Optional debounce.
- Combo support.
- Per-key owner/action introspection.

## Phase 5: More Safe RPC Groups

Candidates:

- HUD colours.
- Radio state.
- Wave height.
- Game speed.
- Blur intensity.

Each needs:

- Safe client implementation.
- Packet validation.
- Smoke command.
- In-game verification.

## Phase 6: Resolution Reporting

Restore resolution reporting with a narrow implementation instead of the
original full hook bundle.

## Phase 7: Linux Build

Produce a current Linux server component or fallback plugin only after:

- 32-bit toolchain setup is documented.
- Build is reproducible.
- Binary loads under open.mp Linux.
- Smoke tests pass.

## Phase 8: Optional Full Client Work

Only after the safe client is stable:

- Revisit broader Direct3D overlay features beyond Target UI.
- Revisit broader DirectInput-dependent behavior beyond Target UI.
- Keep unsafe/full mode opt-in.
- Document version-specific GTA addresses.

## Legacy Side-Channel Endgame

Keep the old side-channel only as a temporary fallback until native coverage is
complete. Do not build new features on top of the legacy transport.

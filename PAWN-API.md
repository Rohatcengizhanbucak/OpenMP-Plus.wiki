# PAWN API

The PAWN API is declared in:

```text
Build/sampp.inc
```

Include it from a gamemode or filterscript:

```pawn
#include <open.mp>
#include <sampp>
```

## Verified Safe API

The following API surface is currently verified in the safe open.mp port.

### Client Detection

```pawn
native bool:IsUsingSAMPP(playerid);
native bool:IsUsingOMPPlus(playerid);
```

Use this before calling client-side features:

```pawn
if (!IsUsingSAMPP(playerid))
{
    SendClientMessage(playerid, -1, "OpenMP-Plus client not detected.");
    return 1;
}
```

### HUD Component Toggle

```pawn
native ToggleHUDComponentForPlayer(playerid, componentid, bool:toggle);
```

Common component IDs:

```pawn
HUD_COMPONENT_ALL
HUD_COMPONENT_AMMO
HUD_COMPONENT_WEAPON
HUD_COMPONENT_HEALTH
HUD_COMPONENT_BREATH
HUD_COMPONENT_ARMOUR
HUD_COMPONENT_MINIMAP
HUD_COMPONENT_CROSSHAIR
HUD_COMPONENT_MONEY
```

Example:

```pawn
ToggleHUDComponentForPlayer(playerid, HUD_COMPONENT_MONEY, false);
```

### Keybinds

```pawn
native SAMPP_BindKey(playerid, key, event_mask = SAMPP_KEY_EVENT_DOWN, const action[] = "");
native SAMPP_UnbindKey(playerid, key);
native SAMPP_ClearKeyBinds(playerid);
forward OnPlayerSAMPPKey(playerid, keyid, keystate, action[]);
```

Example:

```pawn
public OnPlayerSAMPPJoin(playerid, bool:has_plugin)
{
    if (has_plugin)
    {
        SAMPP_BindKey(playerid, SAMPP_KEY_E, SAMPP_KEY_EVENT_DOWN, "interact");
    }
    return 1;
}

public OnPlayerSAMPPKey(playerid, keyid, keystate, action[])
{
    if (keyid == SAMPP_KEY_E &&
        keystate == SAMPP_KEY_STATE_DOWN &&
        !strcmp(action, "interact", true))
    {
        SendClientMessage(playerid, -1, "Interact key pressed.");
    }
    return 1;
}
```

### Target UI

Target UI is the server-driven world interaction menu. PAWN publishes a target
context, the client renders a named prompt and ImGui menu, and the server
receives only `targetid + optionid` when the player selects an option.

```pawn
native SAMPP_TargetBegin(playerid, targetid, const title[], ttl_ms = 500, flags = 0);
native SAMPP_TargetAddOption(playerid, targetid, optionid, const label[], const icon[] = "", bool:enabled = true);
native SAMPP_TargetCommit(playerid, targetid);
native SAMPP_TargetClear(playerid);
forward OnPlayerOMPPlusTargetMode(playerid, targetid, bool:opened);
forward OnPlayerOMPPlusTargetSelect(playerid, targetid, optionid);
```

Feature gate:

```pawn
if (!IsUsingSAMPP(playerid) || !SAMPP_HasFeature(playerid, SAMPP_FEATURE_TARGET))
{
    return 1;
}
```

Basic publication pattern:

```pawn
new targetid = 1000000 + vehicleid;

SAMPP_TargetBegin(playerid, targetid, "Vehicle", 1000);
SAMPP_TargetAddOption(playerid, targetid, 1, "Enter Vehicle", "seat");
SAMPP_TargetAddOption(playerid, targetid, 2, "Toggle Engine", "engine");
SAMPP_TargetCommit(playerid, targetid);
```

Always validate again when the player selects an option:

```pawn
public OnPlayerOMPPlusTargetSelect(playerid, targetid, optionid)
{
    if (!IsPlayerStillAllowedToUseTarget(playerid, targetid))
    {
        return 1;
    }

    switch (optionid)
    {
        case 1: PutPlayerInTargetVehicle(playerid, targetid);
        case 2: ToggleTargetVehicleEngine(playerid, targetid);
    }
    return 1;
}
```

See [[Target UI]] for the full lifecycle, ID design, TTL/refresh guidance, and
vehicle demo behavior.

## Connection Callbacks

```pawn
forward OnPlayerSAMPPJoin(playerid, bool:has_plugin);
forward OnPlayerSAMPPConnect(address[], port);
```

`OnPlayerSAMPPJoin` is the compatibility callback. `OnPlayerOMPPlusReady` is the
new native-name callback. Both are practical places to bind per-player keys after
the native compatibility handshake.

```pawn
forward OnPlayerOMPPlusReady(playerid);
forward OnPlayerOMPPlusKey(playerid, keyid, keystate, action[]);
```

## Resolution API

```pawn
native GetPlayerResolution(playerid, &X, &Y);
forward OnPlayerResolutionChange(playerid, X, Y);
```

Resolution reporting exists in the API, but the current safe client does not restore the original full hook
bundle. Treat resolution behavior as limited until a narrow safe implementation is restored and tested.

## Declared But Not Fully Verified API

The include still declares older SA-MP+ natives. They are kept for source compatibility, but not all are
enabled or verified in the safe open.mp port.

Groups include:

- Extended checkpoints.
- HUD colours.
- Radio station state.
- Wave height.
- Pause menu state.
- Player action toggles.
- Blur intensity.
- Game speed.
- Drive-on-water.
- Reload and weapon behavior.
- Aircraft and jetpack heights.
- Vehicle blips.
- Oxygen and water effects.
- Night vision and thermal vision.

Do not assume an older SA-MP+ native is production-ready in OpenMP-Plus until it has:

- A safe client implementation.
- Packet validation.
- A PAWN smoke test.
- In-game verification.
- Wiki documentation.

## Filterscript Callback Guidance

Multiple filterscripts can receive `OnPlayerSAMPPKey`. Always filter by both key and action:

```pawn
public OnPlayerSAMPPKey(playerid, keyid, keystate, action[])
{
    if (keyid != SAMPP_KEY_M ||
        keystate != SAMPP_KEY_STATE_DOWN ||
        strcmp(action, "menu_toggle", true))
    {
        return 1;
    }

    return ToggleMenu(playerid);
}
```

Avoid calling `SAMPP_ClearKeyBinds` from a shared filterscript unless that script owns all binds for that
player. Prefer unbinding only the keys the script owns.

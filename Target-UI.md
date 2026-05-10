# Target UI

The Target UI is the OpenMP-Plus world interaction menu. It is designed for
FiveM-style interactions such as vehicles, items, doors, NPCs, shops, jobs, and
script-owned objects.

The important rule is that the menu is server-driven:

```text
PAWN decides what can be targeted.
The component sends the target context to the client.
The ASI only renders the prompt/menu and returns targetid + optionid.
The server validates again before applying gameplay.
```

The client never decides that a vehicle, item, or door is valid by itself.

## Requirements

Target UI requires:

- Native OpenMP-Plus server component mode.
- A connected `sampp_client.asi`.
- A client that reports `SAMPP_FEATURE_TARGET`.
- `Build/sampp.inc` in the PAWN include path.

Always gate target features:

```pawn
if (!IsUsingSAMPP(playerid) || !SAMPP_HasFeature(playerid, SAMPP_FEATURE_TARGET))
{
    return 1;
}
```

The include also provides:

```pawn
stock bool:SAMPP_TargetHasUI(playerid)
```

## User Experience

When a valid target context exists, the client shows:

- A premium black target prompt.
- The target title, for example `Demo Vehicle`.
- The `ALT` hint while the menu is closed.

When the player presses `ALT`, the client opens an ImGui target menu and hides
the title/hint prompt. Selecting an option sends only:

```text
targetid
optionid
```

The menu is not a trusted gameplay authority.

## PAWN API

```pawn
native SAMPP_TargetBegin(playerid, targetid, const title[], ttl_ms = 500, flags = 0);
native SAMPP_TargetAddOption(playerid, targetid, optionid, const label[], const icon[] = "", bool:enabled = true);
native SAMPP_TargetCommit(playerid, targetid);
native SAMPP_TargetClear(playerid);
```

Callbacks:

```pawn
forward OnPlayerOMPPlusTargetMode(playerid, targetid, bool:opened);
forward OnPlayerOMPPlusTargetSelect(playerid, targetid, optionid);
```

Compatibility callback names also exist:

```pawn
forward OnPlayerSAMPPTargetMode(playerid, targetid, bool:opened);
forward OnPlayerSAMPPTargetSelect(playerid, targetid, optionid);
```

Prefer the `OMPPlus` callback names for new code.

## Flags

```pawn
#define SAMPP_TARGET_FLAG_HIDE_PROMPT 1
```

Use `SAMPP_TARGET_FLAG_HIDE_PROMPT` when a target context should exist but the
closed eye prompt should not be shown. The vehicle demo uses this when the player
is already inside the target vehicle, so in-vehicle actions can still exist
without drawing the outside prompt.

## Basic Flow

```pawn
#define TARGET_OPTION_OPEN 1
#define TARGET_OPTION_LOCK 2

stock PublishDoorTarget(playerid, doorid, Float:x, Float:y, Float:z)
{
    if (!SAMPP_TargetHasUI(playerid))
    {
        return 1;
    }

    if (GetPlayerDistanceFromPoint(playerid, x, y, z) > 2.0)
    {
        SAMPP_TargetClear(playerid);
        return 1;
    }

    new targetid = 4000000 + doorid;

    if (!SAMPP_TargetBegin(playerid, targetid, "Door", 1000))
    {
        return 1;
    }

    SAMPP_TargetAddOption(playerid, targetid, TARGET_OPTION_OPEN, "Open Door", "door");
    SAMPP_TargetAddOption(playerid, targetid, TARGET_OPTION_LOCK, "Lock Door", "lock");
    SAMPP_TargetCommit(playerid, targetid);
    return 1;
}
```

Then validate again on select:

```pawn
public OnPlayerOMPPlusTargetSelect(playerid, targetid, optionid)
{
    if (!IsValidDoorTargetForPlayer(playerid, targetid))
    {
        return 1;
    }

    if (!IsPlayerStillNearDoor(playerid, targetid))
    {
        return 1;
    }

    switch (optionid)
    {
        case TARGET_OPTION_OPEN:
        {
            OpenDoorForPlayer(playerid, targetid);
        }
        case TARGET_OPTION_LOCK:
        {
            ToggleDoorLock(playerid, targetid);
        }
    }

    SAMPP_TargetClear(playerid);
    return 1;
}
```

## Target IDs

`targetid` should be stable and unique enough for your gamemode.

Do not use random values every frame. Use a predictable namespace:

```pawn
#define TARGET_TYPE_VEHICLE 1
#define TARGET_TYPE_ITEM    2
#define TARGET_TYPE_DOOR    3
#define TARGET_TYPE_NPC     4

stock MakeTargetId(type, localid)
{
    return (type * 1000000) + localid;
}
```

Examples:

```pawn
new vehicleTarget = MakeTargetId(TARGET_TYPE_VEHICLE, vehicleid);
new itemTarget = MakeTargetId(TARGET_TYPE_ITEM, itemid);
new doorTarget = MakeTargetId(TARGET_TYPE_DOOR, doorid);
```

This makes selection callbacks easy to route.

## Option IDs

`optionid` is the gameplay command. Labels are only display text.

Good:

```pawn
#define VEH_OPT_ENTER  1
#define VEH_OPT_ENGINE 2
#define VEH_OPT_HOOD   3
#define VEH_OPT_TRUNK  4
#define VEH_OPT_DOORS  5
#define VEH_OPT_LOCK   6
```

Avoid parsing labels such as `"Open Hood"` to decide behavior. The client can
display a label, but server code must use the numeric `optionid`.

## TTL and Refresh

Target contexts are intentionally short-lived. A common pattern is:

```pawn
#define TARGET_REFRESH_MS 120
#define TARGET_TTL_MS 1200
```

Refresh every 100-150 ms while the target is valid, with a TTL around one second.
This allows the UI to disappear automatically if:

- The player walks away.
- The camera turns away.
- The target is destroyed.
- The player changes state.
- The script stops publishing context.

Do not publish a permanent target context and forget about it. Clear it when the
player is no longer eligible.

## Validation Checklist

Before publishing a target:

- Check `IsUsingSAMPP`.
- Check `SAMPP_FEATURE_TARGET`.
- Check player world and interior.
- Check distance.
- Check camera aim or line-of-sight where relevant.
- Check player state, for example on-foot vs in-vehicle.
- Check permissions, faction, job, ownership, cooldowns.

Before executing a selected option:

- Re-check the same gameplay conditions.
- Re-check the `targetid`.
- Re-check that `optionid` is enabled for this player.
- Re-check server authority state.
- Clear or republish context after the action.

The component already rejects stale or unknown target selections, but the PAWN
script must still validate gameplay.

## Vehicle Demo

The repository includes:

```text
examples/filterscripts/sampp_targetdemo.pwn
examples/filterscripts/sampp_targetdemo.amx
```

Commands:

```text
/targetveh
/targetvehicle
/targetinfo
/targethelp
/targetclear
```

The demo currently spawns an Admiral and exposes target actions:

| Option | Meaning |
| --- | --- |
| `seat` | Put the player in the demo vehicle |
| `engine` | Toggle engine state |
| `hood` | Open or close the hood |
| `trunk` | Open or close the trunk |
| `doors` | Open or close physical doors |
| `lock` | Lock or unlock the vehicle |

The demo publishes the context from `OnPlayerUpdate`, throttled by a refresh
timer. It clears the context when the player is no longer close enough or no
longer looking at the vehicle.

## Target UI vs Key Capture

Use target UI when the player needs to choose from multiple contextual actions.

Use key capture when one key maps to one immediate action.

Examples:

| System | Better Tool |
| --- | --- |
| Pick up one nearby item with `E` | Key capture |
| Vehicle engine/hood/trunk/lock menu | Target UI |
| Door with open/lock/knock options | Target UI |
| Toggle a local HUD mode | Keybind |
| NPC with talk/shop/job options | Target UI |

## Multi-System Ownership

Large gamemodes should not let every filterscript publish independent target
contexts blindly. Build a small server-side target manager that owns final
publication:

```text
Vehicle system -> proposes vehicle options
Door system    -> proposes door options
NPC system     -> proposes NPC options
TargetManager  -> picks best context, builds menu, commits once
```

This prevents competing scripts from clearing or overwriting each other's
contexts.

## Troubleshooting

If no target prompt appears:

- Run `/sampp` and confirm `IsUsingSAMPP=1`.
- Run `/targetinfo` and confirm `TargetFeature=1`.
- Confirm `sampp_targetdemo` is loaded in `config.json`.
- Restart the open.mp server after copying a new `.amx`.
- Confirm the player is close enough and looking at the target.

If the prompt appears but the menu does not open:

- Make sure chat input is closed.
- Press `ALT` once instead of holding it.
- Check that the target context is still being refreshed.

If the option appears but does nothing:

- Check `OnPlayerOMPPlusTargetSelect`.
- Check that `targetid` matches.
- Check that the server-side validation still passes.
- Remember that client selection is intentionally not trusted.

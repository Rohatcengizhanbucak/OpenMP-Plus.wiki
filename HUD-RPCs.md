# HUD RPCs

HUD component toggles are the first low-risk RPC group restored in the safe OpenMP-Plus ASI.

## API

```pawn
ToggleHUDComponentForPlayer(playerid, componentid, bool:toggle);
```

## Components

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

## Example

```pawn
if (IsUsingSAMPP(playerid))
{
    ToggleHUDComponentForPlayer(playerid, HUD_COMPONENT_MONEY, false);
}
```

## Smoke Test Commands

`sampp_smoketest.pwn` provides:

```text
/samppmoney
/samppammo
/samppweapon
/sampphealth
/samppbreath
/sampparmour
/sampparmor
/samppmap
/samppcrosshair
/samppall
```

## Expected Behavior

The command sends a server RPC to the ASI. The ASI toggles the relevant client HUD component locally.

Example messages:

```text
[SA-MP+] HUD money hidden via SA-MP+ RPC.
[SA-MP+] HUD money shown via SA-MP+ RPC.
```

## Recommended Use

Use HUD toggles for:

- Cinematic sequences.
- Custom UI systems.
- Minigames.
- Focused interaction modes.
- Debugging client feature availability.

## Cautions

- Always check `IsUsingSAMPP(playerid)` before relying on HUD state.
- Keep server-side gameplay logic independent of client-only HUD visibility.
- Avoid toggling too many components every tick.
- Restore HUD state when leaving a minigame or custom mode.

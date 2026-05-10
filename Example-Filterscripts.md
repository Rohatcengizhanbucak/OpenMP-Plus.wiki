# Example Filterscripts

The repository ships example filterscripts under:

```text
examples/filterscripts/
```

Each example includes `.pwn` source and compiled `.amx` output.

## sampp_smoketest

Files:

```text
examples/filterscripts/sampp_smoketest.pwn
examples/filterscripts/sampp_smoketest.amx
```

Purpose:

- Verify native client detection.
- Verify HUD RPCs.
- Verify keybind callbacks with `F2` and `B`.

Commands:

```text
/sampp
/sampphelp
/samppkeys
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

Keys:

| Key | Action |
| --- | --- |
| `F2` | Show help |
| `B` | Toggle money HUD |

## sampp_itemdemo

Files:

```text
examples/filterscripts/sampp_itemdemo.pwn
examples/filterscripts/sampp_itemdemo.amx
```

Purpose:

- Show how to use keybind callbacks for world interaction.
- Create an object at the player position.
- Create a 3D text label.
- Use `E` to pick up the nearest item.

Commands:

```text
/itemadd
/itemkeys
/itempickup
/itemhelp
/itemclear
```

Key:

| Key | Action |
| --- | --- |
| `E` | `item_pickup` |

Important PAWN pattern:

```pawn
SAMPP_BindKey(playerid, SAMPP_KEY_E, SAMPP_KEY_EVENT_DOWN, "item_pickup");
```

The callback validates key, state, and action:

```pawn
if (keyid != SAMPP_KEY_E || keystate != SAMPP_KEY_STATE_DOWN || strcmp(action, "item_pickup", true))
{
    return 1;
}
```

## sampp_menudemo

Files:

```text
examples/filterscripts/sampp_menudemo.pwn
examples/filterscripts/sampp_menudemo.amx
```

Purpose:

- Show how to bind `M` through OpenMP-Plus.
- Open and close a player TextDraw menu.
- Demonstrate a non-world-interaction UI keybind.

Commands:

```text
/menu
/menutoggle
/menukeys
/menuhelp
```

Key:

| Key | Action |
| --- | --- |
| `M` | `menu_toggle` |

## sampp_targetdemo

Files:

```text
examples/filterscripts/sampp_targetdemo.pwn
examples/filterscripts/sampp_targetdemo.amx
```

Purpose:

- Demonstrate the server-driven Target UI.
- Spawn a demo Admiral vehicle with `/targetveh`.
- Show a named target prompt before the menu opens.
- Open an ImGui interaction menu with `ALT`.
- Validate every selection again on the server.
- Demonstrate vehicle actions such as engine, hood, trunk, doors, and lock.

Commands:

```text
/targetveh
/targetvehicle
/targetinfo
/targethelp
/targetclear
```

Target options:

| Option | Action |
| --- | --- |
| `seat` | Put the player in the demo vehicle |
| `engine` | Toggle engine state |
| `hood` | Open or close the hood |
| `trunk` | Open or close the trunk |
| `doors` | Open or close physical doors |
| `lock` | Lock or unlock the vehicle |

Important PAWN pattern:

```pawn
SAMPP_TargetBegin(playerid, targetid, "Demo Vehicle", TARGET_DEMO_TTL_MS, flags);
SAMPP_TargetAddOption(playerid, targetid, TARGET_OPTION_ENGINE, "Turn Engine On", "engine");
SAMPP_TargetCommit(playerid, targetid);
```

Selection is handled through:

```pawn
public OnPlayerOMPPlusTargetSelect(playerid, targetid, optionid)
```

See [[Target UI]] for the full design notes.

## Loading All Demos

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

## Shared Keybind Safety

Each demo owns its own key and action. This matters because every filterscript can receive
`OnPlayerSAMPPKey`.

Good:

```pawn
SAMPP_UnbindKey(playerid, SAMPP_KEY_M);
SAMPP_BindKey(playerid, SAMPP_KEY_M, SAMPP_KEY_EVENT_DOWN, "menu_toggle");
```

Risky in shared environments:

```pawn
SAMPP_ClearKeyBinds(playerid);
```

Use clear only in a single owner system.

# Troubleshooting

## ASI Is Not Detected

Symptom:

```text
IsUsingSAMPP=0
```

Check:

- `sampp_client.asi` is next to the `gta_sa.exe` that actually launched.
- An ASI loader is installed in that same GTA folder.
- The ASI file is the current safe build.
- The server is running the matching `components/omp-plus.dll`.
- The server log shows the native component loaded on RPC `220`.
- The server config did not disable the Pawn component.

Common local mistake: copying the ASI into one GTA folder while the launcher
starts a different GTA folder.

## Server Logs `Pawn component not found`

Likely cause:

- `config.json` has a top-level `components` list containing only `omp-plus`.

Fix:

- Remove that shortcut and let open.mp load the default component set.
- Or use a complete explicit component list that includes Pawn and every other
  required open.mp component.

## Native Transport Does Not Complete

Check both halves are from the same build:

```text
<openmp-server>/components/omp-plus.dll
<gta-sa>/sampp_client.asi
```

Replace both files together, restart the server, then reconnect.

## Client Log Does Not Mention OpenMP-Plus

Expected in `log.txt` in the GTA folder:

```text
Starting native open.mp RakClient mode
Native RakClient transport registered RPC 220
```

If those lines are missing:

- The ASI loader did not load `sampp_client.asi`.
- The ASI is in the wrong GTA folder.
- The game crashed before ASI initialization.

## Do I Need Port 7778?

No, not in native mode. Native mode uses the existing open.mp game connection.

Port `server_port + 1` is only for the legacy side-channel fallback.

## Filterscript Changes Do Not Appear In-Game

open.mp may still be running the old `.amx`.

Fix:

1. Recompile the `.pwn`.
2. Copy the new `.amx` to the server `filterscripts` folder.
3. Restart `omp-server.exe`.

## Keybind Does Not Fire

Check:

- `IsUsingSAMPP(playerid)` is true.
- The key is bound after `OnPlayerSAMPPJoin` or `OnPlayerOMPPlusReady`.
- The game window is focused.
- The callback filters the correct `keyid`.
- The callback filters the correct `action[]`.
- Another script did not call `SAMPP_ClearKeyBinds`.

Debug:

```pawn
format(message, sizeof message, "key=%d state=%d action=%s", keyid, keystate, action);
SendClientMessage(playerid, -1, message);
```

## E Or M Works Once Then Stops

Likely cause:

- Another filterscript clears all binds.

Fix:

- Use `SAMPP_UnbindKey` only for the key your script owns.
- Avoid `SAMPP_ClearKeyBinds` in shared filterscript environments.

## TextDraw Menu Does Not Show

Check:

- `sampp_menudemo.amx` is loaded.
- `M` is bound through `OnPlayerSAMPPJoin`.
- Try `/menu` or `/menutoggle` as a fallback.
- Watch chat for `[MenuDemo]` messages.

## Item Pickup Does Not Work

Check:

- `sampp_itemdemo.amx` is loaded.
- Use `/itemadd`.
- Move within pickup range.
- Press `E`.
- Try `/itempickup` as a fallback.

## Client Crashes With Old ASI

Do not use the archived full-hook ASI for this port. The safe ASI is the
intended current client. The old client applies hook behavior immediately and
can crash on GTA SA 1.0 US in the open.mp test path.

## GitHub Wiki Repo Not Found

If:

```text
OpenMP-Plus.wiki.git
```

returns repository not found, the GitHub Wiki may not be enabled or no first
wiki page exists yet. Enable Wiki in repository settings or create the first
page in the GitHub UI, then push the wiki repository.

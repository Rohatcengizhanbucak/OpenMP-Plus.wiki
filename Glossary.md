# Glossary

## ASI

A GTA San Andreas plugin file loaded by an ASI loader. OpenMP-Plus ships
`sampp_client.asi`.

## ASI Loader

A GTA San Andreas loader that makes `.asi` plugins load at game startup. Common
loader layouts include `vorbisFile.dll` plus `vorbisHooked.dll`, or a proxy such
as `dinput8.dll` or `version.dll`.

## Native Component

An open.mp component loaded from the `components` directory. OpenMP-Plus native
server mode uses `components/omp-plus.dll`.

## Native Transport

The current default OpenMP-Plus transport. It sends custom RPC `220` through the
existing open.mp player connection instead of opening a second UDP port.

## Side-Channel

The old SA-MP+ fallback transport. It creates a secondary network connection
between `sampp_server.dll` and `sampp_client.asi` on `server_port + 1`. It is not
the native default.

## Safe ASI

The current OpenMP-Plus client mode. It uses the game's existing RakClient
connection and handles limited RPCs. Simple keybind callbacks use WinAPI
polling, while Target UI uses a narrow overlay/input path.

## Legacy Plugin

An open.mp plugin loaded through the `pawn.legacy_plugins` configuration array.
OpenMP-Plus keeps `sampp_server.dll` only as a legacy fallback.

## RPC

Remote procedure call. OpenMP-Plus native mode uses RPC messages on the existing
game connection for client features.

## PAWN Native

A function exposed by the server component to PAWN scripts, for example
`IsUsingSAMPP`.

## PAWN Callback

A function called from the component into PAWN scripts, for example
`OnPlayerSAMPPKey`.

## Keybind Action

A short string associated with a bound key, for example `item_pickup` or
`menu_toggle`. Scripts should filter by action before handling a key callback.

## Target Context

A short-lived server-published interaction context containing a `targetid`, a
title, flags, and a list of options. The client renders this as the Target UI.

## Target Option

A numeric `optionid` plus display label/icon sent inside a target context. PAWN
must use the numeric `optionid` for gameplay and treat the label as display-only.

## Target UI

The OpenMP-Plus world interaction prompt and ImGui menu. It is server-driven:
PAWN publishes valid context, the client renders it, and PAWN validates again on
selection.

## Smoke Test

A small script or command used to prove a feature works in-game.

## open.mp

A modern multiplayer server platform compatible with SA-MP-style PAWN scripting.

# Glossary

## ASI

A GTA San Andreas plugin file loaded by an ASI loader. OpenMP-Plus ships `sampp_client.asi`.

## Side-Channel

A secondary network connection between `sampp_server.dll` and `sampp_client.asi`.
It runs on `server_port + 1`.

## Safe ASI

The current OpenMP-Plus client mode. It connects to the side-channel and handles limited RPCs
without Direct3D or DirectInput hooks.

## Legacy Plugin

An open.mp plugin loaded through the `pawn.legacy_plugins` configuration array.

## RPC

Remote procedure call. OpenMP-Plus uses RPC messages across the side-channel for client features.

## PAWN Native

A function exposed by the server plugin to PAWN scripts, for example `IsUsingSAMPP`.

## PAWN Callback

A function called from the plugin into PAWN scripts, for example `OnPlayerSAMPPKey`.

## Keybind Action

A short string associated with a bound key, for example `item_pickup` or `menu_toggle`.
Scripts should filter by action before handling a key callback.

## Smoke Test

A small script or command used to prove a feature works in-game.

## open.mp

A modern multiplayer server platform compatible with SA-MP-style PAWN scripting.

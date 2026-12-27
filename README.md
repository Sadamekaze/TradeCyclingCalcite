# TradeCyclingCalcite

Use the [Trade Cycling mod](https://github.com/henkelmax/trade-cycling) by Max Henkel on Calcite servers.

A server-side Calcite WASM plugin for Minecraft 26.4.1 (protocol 779). It accepts the empty play payload `trade_cycling:cycle_trades` sent by Henkelmax's Trade Cycling button or keybind. A player with the mod can request a reroll in an open villager trading menu. Vanilla players can join and trade normally. The plugin adds no command or button of its own.

Calcite checks the current merchant on the server. Cycling requires a villager with a job site and zero trading XP. The original offers are replaced through Calcite's merchant reset API, which also refreshes the open trading menu.

## How to use it

1. Install [Trade Cycling](https://modrinth.com/mod/trade-cycling) on your Minecraft client.
2. Open the trading screen of a villager with a job site and zero trading XP.
3. Click **Cycle Trades** or press the mod's keybind, **C** by default. The new offers appear in the open trading screen.

## Install

1. Download **trade_cycling.calcite** from [GitHub Releases](https://github.com/Sadamekaze/TradeCyclingCalcite/releases/latest).
2. Stop Calcite and copy the bundle into the server's `plugins/` folder.
3. Start the server and check the console for `Loaded plugin trade_cycling`.

On a server that requires explicit capability grants, add this to `plugins/capabilities.toml`.

```toml
[plugins.trade_cycling]
grant = ["modded_clients", "world_write"]
```

Use Calcite for protocol 779 with the merchant and custom payload APIs. The bundle declares API 1.37, matching the upstream SDK used to build it (commit `8a7319e`). Clients that want the feature need a compatible Trade Cycling release for their loader.

## Build from source

The SDK dependency in `calx.toml` points to the sibling Calcite checkout. Use the upstream SDK above. From this project directory, build and pack with Calx and the Calcite CLI.

```powershell
New-Item -ItemType Directory -Force build/package | Out-Null
calx check src/main/trade_cycling.calx
calx build --target wasm32 --release src/main/trade_cycling.calx -o build/package/plugin.wasm
Copy-Item plugin.toml build/package/plugin.toml
../../Calcite-Sever-Test-Plugins/calcite.exe --pack-plugin build/package
Move-Item build/package.calcite build/trade_cycling.calcite -Force
```

## Verification

Tested with the official Windows x64 build of Calcite v1.0.0 for Minecraft 26.4.1. On Fabric with Trade Cycling 1.0.24, clicking Cycle Trades replaced the fixture's offers in the open menu and in server data. A separate vanilla client joined the same server, had no cycling button, and completed a normal villager trade.


## Releases

GitHub Actions builds every push to main and publishes a GitHub Release on a matching version tag, such as v0.1.0. Releases include the plugin bundle, source archive and SHA-256 checksums.

For Calcite Studio, configure the repository secret CALCITE_CREATOR_KEY and set the repository variable CALCITE_STUDIO_ENABLED to true. The workflow submits the verified GitHub release for review. The Studio project is a compatibility plugin for the original mod.

## Credits

[Max Henkel](https://github.com/henkelmax) created the original Trade Cycling mod. TradeCyclingCalcite provides the server-side compatibility layer for Calcite.

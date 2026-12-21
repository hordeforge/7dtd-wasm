# In-game integration (GameBridge)

## What the bridge does

- Loads once per process: `ModApi.InitMod` gates on
  `GameManager.IsDedicatedServer`, and both the `BridgeHost.Start` call and
  the Harmony patch pass are one-shot, so a second `InitMod` (a server-side
  mod reload) is ignored, in the patch case without a log line.
- Only acts on dedicated servers (`GameManager.IsDedicatedServer`); on
  clients it logs a note and exits.
- Bootstraps the native Wasmtime library from `<modlet>/Native/` before
  any Wasmtime type is touched. On Windows it prepends `Native/` to
  `PATH` (consulted on every library load). On Linux the loader captures
  `LD_LIBRARY_PATH` at process start, so the server must be started with
  `<modlet>/Native/` already on it; on macOS the same holds for
  `DYLD_LIBRARY_PATH`, and the probe and the logged instruction name
  `libwasmtime.dylib` there. The bridge probes resolution at init and logs
  exact instructions when the engine is not resolvable (see
  docs/ACCEPTANCE.md for the working acceptance setup).
- Starts the host, scans `<install>/Mods/Wasm/<id>/module.wasm` and then
  each staged modlet's own `Wasm/<id>/module.wasm` (the primary tree wins
  per id, see docs/CONFIG.md) for guest modules, initializes them, and
  patches `GameManager.Update`.

## Tick dispatch

`GameTickHook.Postfix` runs after `GameManager.Update` on dedicated servers
(once per game tick, 20 TPS) and calls `BridgeHost.Tick()`, which dispatches
`tick` to every loaded guest with the bridge's own monotonic counter as the
tick number. `GameTimer.Instance.ticks` reads 0 on the dedicated server
(observed in the acceptance run), so the bridge does not use it. The postfix
is try/caught so a host failure never breaks the game loop.

### What the operator sees

Every tick dispatch is timed (one sample per tick, through
`BridgeHost.Timer`, a `HordeForge.WasmHost.Core.MonotonicTimer` over the
process `Stopwatch` by default, and the same timer measures each guest call
inside the host) and rolled into a one-minute window by
`HordeForge.WasmHost.Core.TickTelemetry`:

| Signal | Level | When |
|---|---|---|
| heartbeat | `Out` | every 1200 ticks (60 s at 20 TPS): tick number, module count, last/avg/max dispatch cost, failure and slow-tick totals, and the guests that failed since the previous heartbeat |
| slow dispatch | `Warning` | a dispatch over 25 ms, half a 20 TPS frame, naming the guest whose last call cost the most; capped at one per second, `tick` failure logs are capped separately |
| tick failure | `Warning` | a guest that trapped, exhausted fuel, or errored on `on_tick`, naming the tick, the mod, and the fuel the call consumed |
| tick hook failure | `Error` | a fault that escaped the dispatch itself, naming the tick; capped at one per second, with the running suppressed count reported |
| join failure | `Warning` | a guest whose `on_player_join` trapped, exhausted fuel, or errored |
| shutdown summary | `Out` | totals for the whole run, printed only when an embedder calls `BridgeHost.Shutdown()`; nothing in the mod calls it, so a live server never prints it |

Per-guest cost is measured on every call (`WasmMod.LastCallMs`), so the
slow-dispatch warning names the guest that spent the frame rather than only
the total. It is read on the warning path, which is capped at one per
second, never on the tick rate.

A failure caught on the host side (world time, chat, the sense snapshot,
bot spawn and despawn, the glide buff) is logged as the exception, so the
log carries its type and stack and not only its message. The stack is
flattened onto the line that reports it
(`HordeForge.WasmHost.Registry.TextSanitizer.Describe`), so one fault is one
log entry rather than a dozen lines a line-oriented reader would see as
unrelated entries. Each of those
lines is rate capped, so the extra lines cost one write per second at
most. Diagnostics that quote guest- or file-supplied text (manifest and
parser errors, trap details) keep the control-character filter and log the
message only, because a stack would carry that text unsanitized.

Silence from the bridge is therefore a fault, not the healthy state: a
missing heartbeat means the tick hook stopped firing. The same summary is
printed by `wasm status` on demand, alongside the per-module call, trap,
fuel-exhausted, error, and total-fuel counters and the limits in force (fuel
per call, memory ceiling, module size cap, guest stdio), read back from the
running host and logged at start. Guests that spam are rate capped; the
running drop totals surface in `wasm status` and every 100th dropped line is
logged.

## Verified game API surface (via tools/targetcheck; V3.5.0 b16)

Every row below was checked against the V3.5.0 b16 dedicated
`Assembly-CSharp.dll` (sha256 `1c29d6724...`, 11809792 bytes) with
`make bridge-check`, and the net48 bridge compiles against the same install.
The live V3.5.0 acceptance run exercised the tick hook, the join hook patch,
world time, settings, chat, the sense and sim-command surface with the
unmodified zdtd brains, and the shutdown hooks. The join dispatch and the
parachute glide were not driven on V3.5.0: no player was in the world.
Those remain b14/b9 evidence, see [ACCEPTANCE.md](ACCEPTANCE.md).

| Member | Verified signature |
|---|---|
| `GameManager.Update` | `void()` instance |
| `GameManager.IsDedicatedServer` | static property |
| `GameManager.Instance` | static field |
| `GameManager.World` | instance property |
| `GameManager.ChatMessageServer` | `void(ClientInfo, EChatType, int, string, List<int>, EMessageSender, BbCodeSupportMode)` |
| `GameManager.RequestToSpawnPlayer` | `void(ClientInfo, int, PlayerProfile, int)` |
| `ClientInfo.playerName`, `ClientInfo.entityId` | instance fields |
| `ConsoleCmdAbstract.getCommands/getDescription/getHelp/Execute` | `string[]()`, `string()`, `string()`, `void(List<string>, CommandSenderInfo)` |
| `ConsoleCmdAbstract.DefaultPermissionLevel` | `int` instance property (overridden as a property, not as the `get_` accessor method) |
| `SdtdConsole.Output` | `void(string)` instance |
| `SingletonMonoBehaviour<T>.Instance` | static field |
| `World.Entities` | instance field |
| `World.GetEntity` | `Entity(int)` |
| `World.SpawnEntityInWorld` | `void(Entity)` |
| `World.GetWorldTime` | `ulong()` |
| `Entity.entityId`, `Entity.position` | instance fields |
| `Entity.SetPosition` | `void(Vector3, bool)` |
| `Entity.SetRotation` | `void(Vector3)` |
| `EntityAlive.Health` | instance property |
| `EntityAlive.IsDead` | `bool()` |
| `EntityAlive.SetDead` | `void()` |
| `EntityAlive.DamageEntity` | `int(DamageSource, int, bool, float)` |
| `EntityAlive.equipment`, `EntityAlive.Buffs` | instance fields |
| `EntityBuffs.AddBuff` | `BuffStatus(string, int, bool, bool, float, string)` (the trailing instigator item name was added in V3.5.0) |
| `EntityBuffs.RemoveBuff` | `void(string, int, bool)` |
| `EntityBuffs.HasBuff` | `bool(string)` |
| `Equipment.GetSlotCount` | `int()` instance (the grid length, 13) |
| `Equipment.GetSlotItem` | `ItemValue(int)` instance |
| `ItemValue.IsEmpty` | `bool()` |
| `ItemValue.ItemClass` | instance property |
| `ItemClass.HasAnyTags` | ``bool(FastTags`1<Global>)`` |
| `EntityFactory.CreateEntity` | static `Entity(int, Vector3, Vector3)` |
| `EntityClass.FromString` | static `int(string)` |
| `Log` (LogLibrary) | static `Out`, `Warning`, `Error` |
| `ModEvents.WorldShuttingDown`, `ModEvents.GameShutdown` | static fields (event handlers registered by `ModApi`) |
| `EChatType.Global`, `EMessageSender.Server`, `GeneratedTextManager.BbCodeSupportMode.NotSupported` | enum members |

The `World`, `Entity`, `EntityAlive`, `EntityFactory`, `EntityClass`,
`EntityBuffs`, `Equipment`, `ItemValue`, and `ItemClass` rows back the bot
servant (`Bridge/BotServant.cs`).

A row marked "field" is checked as a field or a property, whichever the game
exposes; a row marked "property" is checked as a property.

Console output goes through `SingletonMonoBehaviour<SdtdConsole>.Instance.Output(...)`.
This differs from pre-V3 guides that used `SdtdConsole.Instance`, which no
longer exists on V3.

## Console commands

`wasm list`, `wasm load`, `wasm reload <id>`, `wasm unload <id>`,
`wasm status` (the default when no subcommand is given; the full report:
limits, per-module counters, dropped line summaries), `wasm help`. `help
wasm` in the game prints the same list. An unknown subcommand, and any
argument past the ones a subcommand takes, print the same usage list rather
than falling through to the status report, so a typo does not read like a
successful command.

`wasm` is an admin command. `CmdWasm` declares the same admin level (1000)
the game's own server commands do, so the game refuses it to a player whose
own level does not reach it, on telnet and in game alike. That covers the
whole command rather than only the three subcommands that change what runs,
because the game checks one permission per command; an operator who wants a
different level for this one command sets it in the server's admin
permissions, which the game honors in preference to the declared default.

Each subcommand says what it did, at the console the operator typed it in:

- `wasm list` prints the loaded module ids, one per line, so the next
  command can copy one. When nothing is loaded it says how to load the
  first one.
- `wasm load` names the modules it loaded and prints a `skipped` line, with
  the reason, for every module or tree the scan refused. A module sitting
  in `Mods/Wasm` that never appears is explained there instead of only in
  the server log.
- `wasm reload <id>` and `wasm unload <id>` print the reason a load was
  refused (no `module.wasm`, a malformed `wasm-mod.toml`, a module over the
  size cap, an id that is not loaded) and then the ids that are loaded, so
  a mistyped id is corrected from the console. An unload whose shutdown
  export failed says so on the same command; the module is gone either way.

## Player join events

The bridge patches `GameManager.RequestToSpawnPlayer` (verified:
`void(ClientInfo, int, PlayerProfile, int)`) with a Harmony postfix
(`Hooks/PlayerSpawnHook`). When a player requests to spawn into the world,
the handler reads `ClientInfo.playerName` and dispatches it to every guest
that exports the optional `on_player_join` handler. A join whose
`ClientInfo.playerName` is empty is dropped before both the log line and the
dispatch, so an empty name reads as silence, not as a guest that saw the
join. The join log line records the entity id and that the dispatch
happened, not the name: a name in the server log outlives the session and
identifies a player.

Hook history (found live in the acceptance run): `GameManager.OnClientSpawned`
does not fire on the dedicated server, and neither does the
`PlayerSpawnedInWorld` method for remote joins; `RequestToSpawnPlayer` is
the server-side entry point the game itself logs on every join. Note that
the hook also fires on respawns, not only on first join; guests that care
should track state across calls.

## Shutdown

`ModApi` registers handlers on `ModEvents.WorldShuttingDown` and
`ModEvents.GameShutdown` and calls `BridgeHost.Shutdown()` from either. The
bridge runs every guest's shutdown export, despawns the bots the servant
created while the world is still intact, logs the run summary, and disposes
the Wasmtime engine. `Shutdown` is idempotent, so the second event is a
no-op. Both events fire in the acceptance run and the V3.5.0 five-guest
run keeps the clean shutdown path: without them a V3.4.0 dedicated server
with `fps-bot` loaded faulted with SIGSEGV after `OnApplicationQuit`; see
[ACCEPTANCE.md](ACCEPTANCE.md).

## Settings

Guest settings are TOML: shared `<install>/Mods/Wasm/wasm.toml` (or, when
that file is absent, the first `wasm.toml` in a staged modlet's `Wasm/`
tree) plus each mod's `wasm-mod.toml`. The schema, defaults, and resolution
order are owned by [docs/CONFIG.md](CONFIG.md). Operational notes: the
bridge re-reads the shared file when its last write time and its length
both change (a copy or restore that preserves the timestamp is still
picked up), probed at most every 500 ms from `get_setting` traffic, so
edits apply without a restart; the settings files are read by the host and
served to guests, so do not put secrets in them.

## Known gaps

- The bridge and its guests have live evidence on the stock V3.5.0 b16
  dedicated server: five guests loaded, ticked, read world time and settings,
  chatted, and the unmodified zdtd brains spawned bodies and fired through
  sense and sim commands. Shutdown now disposes the host and exits clean.
  Player join dispatch and the parachute glide were not driven on V3.5.0
  because no player was in the world; those still rest on V 3.1.0 b14 and
  V3.2.0 b9 evidence. The b18 and b10 runs are dated history in the same
  document. See
  `evidence/acceptance-1/`, `evidence/playtest-1/`, and `docs/ACCEPTANCE.md`.
- The b18 sense scan exposed a live bug the unit suite cannot reach: the
  pooled `EntityRecord` array was never constructed, so the first alive
  entity threw NRE in `BotServant.WriteSenseLocked`. Fixed in the constructor
  and re-proven live; see `docs/ACCEPTANCE.md`.
- Guest log and chat rate capping are bridge code; the log cap was
  exercised in the acceptance run (drop counter in `wasm status`), not by
  host unit tests.

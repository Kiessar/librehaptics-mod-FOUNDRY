# FOUNDRY EventTap — tuning state (beta 0.2.0-beta, updated 2026-12-18)

Everything needed to resume, tune or hand off without redoing the exploration.

## Target

- Game: **FOUNDRY** (Steam appid **983870**, folder `FOUNDRY`, exe `Foundry.exe`, buildid 23077581,
  version.txt `0.6.0.26518`), **Unity Mono** (UnityPlayer v2022.3.51, `MonoBleedingEdge/EmbedRuntime/mono-2.0-bdwgc.dll`,
  managed `foundry_Data/Managed/Assembly-CSharp.dll` + `Main.dll` + `Channel3.dll`), **not IL2CPP**.
- Host: **BepInEx 5.4.23.6 (win x64)** unzipped into the game folder (`BepInEx/core`, `winhttp.dll`,
  `doorstop_config.ini`). No interop, no Il2CppDumper.
- Dump: `E:\dev\truegear-mods\dump\foundry\dump.cs` — written by `E:\dev\eventforge\tools\mono-dump`
  from `foundry_Data/Managed/Assembly-CSharp.dll` (141 types), `Main.dll` (2 477), `Channel3.dll` (121):
  2 739 top-level types, 13 966 methods, 1 668 nested types skipped. (ThirdParty.dll, mcs.dll, PolyFew stay out.)
  Gameplay logic is mostly native (`extern` methods with RVA 0 -> not hookable); the managed layer is the
  UI/render side and 140 `XxxEvent : LockstepEvent` classes that each override `processEvent()`.
- Transport used for the playtests (0.1.0-beta): **LibreHaptics Player Desktop** (`E:\dev\librehaptics-phone\desktop-build\LibreHaptics.exe`),
  bHaptics SDK1 emulator on `ws://127.0.0.1:15881/v2/feedbacks`, TrueGear vest over BLE (80 % vibration).
- Transport since 0.2.0-beta: **LH Native ABI** - 64-byte `LH_EventPacket` over UDP `127.0.0.1:19800`
  (Player `LocalUdpEventPort`) + the Player's 128 KB Windows SHM ring, via the vendored
  `sdk/csharp/LhClient.cs` (LibreHaptics-Docs). `SendSetActiveGame("pc-FOUNDRY")` runs once at startup;
  every packet carries the FNV-1a hash of its effect tag (`metadata.id`) so `.lhfxpack` overrides /
  mutes in `user_overrides/` or `packs/pc-FOUNDRY/` match. Vibro layers send `SuppressEms`; bus comes
  from `metadata.target_bus`; attack sharpness = `1 - attack_ms/120`; `decay_ms` is floored to 92 ms for
  torso one-shots (ERM rule). **Not yet play-tested on the vest** - build + validation only (the
  0.2.0-beta logical check is a compile + `lh_validate_manifest.py` pass; the 0.1.0-beta LFHX mapping
  itself is unchanged, only the tag ids were renamed).

## Artifacts

    dev/events.json                       1 266 candidates from extract (26 forced includes -> category signal)
    dev/report.md                         full extraction report
    dev/captures/round1-starter-hooks.jsonl   127.7 s, the 60 generic starter hooks (noise baseline)
    dev/captures/round2-curated-dynamite.jsonl 439.4 s, 42 curated hooks, user threw dynamite + placed 4 buildings
    mapping.json                          tuned LHFX mapping, SOURCE OF TRUTH, embedded in the DLL (DefaultMapping.g.cs)
    src/                                  generated BepInEx 5 project, 42 hooks (see src/generation.json)

## Selection (src/generation.json)

`gen --unity mono --allow-virtual --ids <42 ids> --default-mapping mapping.json --game-assemblies Assembly-CSharp.dll,Main.dll,Channel3.dll`.

- 26 `XxxEvent.processEvent` lockstep events forced in with `extract --include` (the token classifier drops
  `processEvent`; score fixed 0.5, category `signal`) — `--allow-virtual` is required because every one is
  an `override` (under Mono a base-class hook never runs for an overridden method, so each concrete class is patched).
- 16 managed callbacks/pickups: `DynamiteGO.triggerExplosion`, `ExplodingProjectileExplosion2.Explode`,
  `FracturedObject.applyExplosionForce`, `RenderCharacter.triggerDynamiteThrow`, `RenderCharacter.triggerExplosiveDetonator`,
  `RenderCharacter.updateFootstepSound`, `RenderCharacter.onSwimStateChanged`, `CharacterJetpack.consumeFuelEventCallback`,
  `InfoMessageSystem.showItemPickupCharacterInfoMessage`, `InfoMessageSystem.nativeItemPickupCharacterInfoMessage`,
  `TrainTopGO.onTrainVehicleCollision`, `TrainVehicleGO.onTrainVehicleCollision`, `NativelyManagedCritterController.onHurt`,
  `HotkeyBarSlot._Pickup`, `DroneMinerGO.notifyAboutDroneTakeOff`, `SkyPlatformViz.OrbitalWeaponFired`.
- Dropped from the starter set: generic token-classifier noise (`RenderCharacter.autoFixCollision` 28 Hz,
  `DecorationSystem.OnCollisionDestroy` 15.6 Hz, `PlacementHelper*` collision/animation per-frame, ladder/door triggers).

## What fired in the captures

Round 1 (starter hooks, 127.7 s, 13 398 events): `RenderCharacter.updateFootstepSound` 55 Hz, `autoFixCollision` 28 Hz,
`DecorationSystem.OnCollisionDestroy` 1 989, `PlacementHelperGrid.OnBuildableObjectCollision` 339,
`PlacementHelperCollision.updateCollisionAnimation` 258, `MovingPlatformGO.OnTriggerStay` 129, pickup messages 11.

Round 2 (curated, 439.4 s, 28 226 events, 11 ids fired):

| id | count | note |
|----|-------|------|
| `RenderCharacter.updateFootstepSound` | 25 999 | 59 Hz, `speedToUse` 6..10 |
| `DroneMinerGO.notifyAboutDroneTakeOff` | 2 196 | 5 Hz idle poll, `droneIdx` 0..3 — NOT an event, unmapped |
| `InfoMessageSystem.*ItemPickupCharacterInfoMessage` | 6 + 6 | `count` 1, `totalCount` 26..31 |
| `BuildEntityEvent.processEvent` | 4 | user placed buildings |
| `DynamiteTriggerExplosionEvent.processEvent` | 4 | lockstep explosion |
| `DynamiteGO.triggerExplosion` | 2 | managed visual, +3 ms after lockstep |
| `FracturedObject.applyExplosionForce` | 2 | +11 ms, `force` 1000, `radius` 5 |
| `DynamiteThrowEvent.processEvent` | 3 | |
| `DynamiteLandingEvent.processEvent` | 3 | throw -> landing 286 ms; landing -> explosion 2 165 ms (fuse) |
| `DynamitePickupEvent.processEvent` | 1 | |

Never fired in round 2: `CharacterJetpack.consumeFuelEventCallback`, `GrappleHookEvent`, `CritterPickUpEvent`,
`CritterPlaceEvent`, `CritterInteractionEvent`, `SectorUnlockEvent`, `ExplorationTierUnlockEvent`,
`CompleteQuestEvent`, `QueueResearchEvent`, `DrillBotInteraction`, `PlaceDrillBotEvent`, `RemoveDrillBotEvent`,
`UseWaterToolEvent`, `TrainVehicleHornEvent`, `OrbitalWeaponEvent`, `DiscoverEntityEvent`, `ItemDropEvent`,
`DroppedItemInteractionEvent`, `SpaceShipPurchaseEvent`, `UpgradeEntityEvent`, `ToggleBuildableEntity`,
`ExplodingProjectileExplosion2.Explode`/`CheckCollision`, `RenderCharacter.triggerDynamiteThrow`,
`triggerExplosiveDetonator`, `onSwimStateChanged`, `SkyPlatformViz.OrbitalWeaponFired`, `HotkeyBarSlot._Pickup`.

## Mapping (8 rules, all LHFX v1.1, `tools/lhfx-validate` 8/8 OK)

| # | event | effect | intensity | notes |
|---|-------|--------|-----------|-------|
| 0 | `DynamiteTriggerExplosionEvent.processEvent` | body 0.95 whole torso 800 ms + sharp front hit 260 ms | `0.95` | mutex `foundry.explosion` 600 ms, cooldown 350, bus `CRITICAL_IMPACT` |
| 1 | `DynamiteGO.triggerExplosion` | body 0.95 (fallback) | `0.95` | same mutex — never stacks; fires only if rule 0 did not |
| 2 | `DynamiteThrowEvent.processEvent` | short front tap 180 ms | `0.30` | cooldown 150 |
| 3 | `DynamiteLandingEvent.processEvent` | tiny front tick 90 ms | `0.14` | cooldown 120 |
| 4 | `DynamitePickupEvent.processEvent` | front blip 100 ms | `0.12` | bus `UI_FEEDBACK` |
| 5 | `BuildEntityEvent.processEvent` | torso thump both sides 240 ms | `0.36` | |
| 6 | `InfoMessageSystem.showItemPickupCharacterInfoMessage` | front blip 100 ms | `clamp(0.14 + 0.01*count, 0.14, 0.22)` | `when: count > 0`, cooldown 90 |
| 7 | `RenderCharacter.updateFootstepSound` | front step 90 ms | `clamp(0.05 + 0.01*speedToUse, 0.06, 0.16)` | `when: speedToUse > 3`, cooldown 260 ms (hook fires at 59 Hz) |

**Effect tags (0.2.0+)** - LHFX `metadata.id`, PascalCase, FNV-1a-hashed into `effect_hash`:

| tag | rule(s) |
|-----|---------|
| `FoundryDynamiteExplosion` | 0 + 1 (same physical explosion, one tag so one override/mute hits both) |
| `FoundryDynamiteThrow` | 2 |
| `FoundryDynamiteLand` | 3 |
| `FoundryDynamitePickup` | 4 |
| `FoundryBuildPlace` | 5 |
| `FoundryItemPickup` | 6 |
| `FoundryFootstep` | 7 |

Deliberately unmapped: `FracturedObject.applyExplosionForce` (same physical blast, fires twice per throw),
`DroneMinerGO.notifyAboutDroneTakeOff` (5 Hz idle poll).

Config during the playtest (`<game>/BepInEx/config/dev.chris.eventforge.foundry.cfg`): `CaptureOnly=false`,
`DebugLog=true`, `TestPulseOnLoad=true`, `CaptureEvents=true`, `MaxEventsPerSecond=200`, `MinIntervalMs=0`,
`ForwardSourceCamera=true`. The on-load F/R/B/L test pattern (0.45) fired once and `transport reachable` was logged.

**User verdict (2026-12-18): dynamite explosion and building placement are felt.** The other 6 rules were
not individually confirmed (the user ran out of time; footsteps/pickup/dynamite throw/landing are unverified by ear).

## Lessons already applied (do not "fix" them back)

1. Mono game: nothing of the IL2CPP pipeline applies (no GameAssembly.dll, no il2cpp_data, no interop, no dump.cs
   from Il2CppDumper, no BepInEx 6). `tools/mono-dump` + `--game-assemblies` + `--unity mono` replaced all of it.
2. The generic classifier on this builder is useless for gameplay: it returns UI and per-frame physics noise.
   The real vocabulary is the 140 `LockstepEvent` subclasses (`--include ...processEvent`) + managed callbacks.
3. `processEvent()` has no parameters and generated prefixes capture only method parameters, so Lockstep events
   arrive with no payload (`characterHash`, `itemTemplateId`, `appliedForce*` are fields and not captured).
4. `updateFootstepSound` runs every frame (59 Hz) -> rule cooldown 260 ms; `DroneMinerGO.notifyAboutDroneTakeOff`
   is a 5 Hz status broadcast, not a take-off event -> no rule.
5. Explosion arrives 3–11 ms apart through three hooks -> one `mutex` group; map the lockstep event, keep the
   managed one as fallback only.
6. `DroneMinerGO.notifyAboutDroneTakeOff` / `TriggerGameExit` etc. prove the hook list is live even when "nothing"
   seems to happen — always run `eventforge analyze` on the capture before blaming a mapping.
7. Never `Stop-Process` LibreHaptics while the vest is connected; restart it cleanly (BLE phantom otherwise).

## Rebuild / redeploy

    cd E:\dev\eventforge
    # dump (only after a game update)
    dotnet run --project tools/mono-dump -c Release -- E:/dev/truegear-mods/dump/foundry/dump.cs \
        E:/SteamLibrary/steamapps/common/FOUNDRY/foundry_Data/Managed/Assembly-CSharp.dll \
        E:/SteamLibrary/steamapps/common/FOUNDRY/foundry_Data/Managed/Main.dll \
        E:/SteamLibrary/steamapps/common/FOUNDRY/foundry_Data/Managed/Channel3.dll
    python -m eventforge extract E:/dev/truegear-mods/dump/foundry/dump.cs --out ../eventforge-mods/foundry \
        --game foundry --game-assemblies Assembly-CSharp.dll,Main.dll,Channel3.dll --include "<26 XxxEvent.processEvent ids>"
    python -m eventforge gen ../librehaptics-mod-FOUNDRY/dev/events.json --out ../librehaptics-mod-FOUNDRY/src \
        --game-dir "E:/SteamLibrary/steamapps/common/FOUNDRY" --name FoundryEventTap \
        --guid dev.chris.eventforge.foundry --display "FOUNDRY EventTap (EventForge)" \
        --variant LhNative --unity mono --allow-virtual --ids "<42 ids>" --active-game pc-FOUNDRY \
        --default-mapping ../librehaptics-mod-FOUNDRY/mapping.json
    cd ../librehaptics-mod-FOUNDRY && ./scripts/build_release.sh 0.2.0-beta

Tuning only needs `mapping.json` copied to `<game>/BepInEx/config/EventForge/FoundryEventTap/mapping.json`
(hot-reloaded, ~2 s) — no rebuild, no game restart.

## State of the game folder right now

- `BepInEx/` 5.4.23.6 + `winhttp.dll` + `doorstop_config.ini` installed (this mod does not bundle it).
- `BepInEx/plugins/` — empty since 2026-12-18 22:00 (the 0.1.0-beta LibreHaptics-variant dll was moved to
  `hermes\cache\scratch\modfoundry-backup\FoundryEventTap.dll` for the Player install test, which never ran).
  Re-install with `python -m eventforge install ../librehaptics-mod-FOUNDRY/src --game-dir "E:/SteamLibrary/steamapps/common/FOUNDRY" --variant LhNative --name FoundryEventTap.dll`.
- `BepInEx/config/dev.chris.eventforge.foundry.cfg` — still the 0.1.0-beta layout (`Transport.Url = ws://...15881`);
  the LhNative build binds `Transport.Host/Port/UseSharedMemory/ActiveGame` instead (stale keys are ignored,
  delete the file to get the new defaults).
- `BepInEx/config/EventForge/FoundryEventTap/mapping.json` — copy of this repo's mapping (hot-reloaded).

## Open items

1. **No payload on lockstep events.** `processEvent()` has no parameters; owner-field capture (read public fields
   of `__instance`, e.g. `characterHash`, `itemTemplateId`, `appliedForce*`, `worldBuildPos`, `appliedForceXSum`)
   is not implemented in EventForge gen yet. Until then explosion/build/throw intensities are fixed values and
   effects cannot be scaled by force, item type or position.
2. **Player pose is missing.** No player type is configured (`player_candidates` found none: FOUNDRY's `Character`
   has no hp-like float fields and is not a MonoBehaviour), so events carry no `px/py/pz/fwd_x/fwd_z/hp/speed`.
   Directional/spatial effects are impossible until a pose source (e.g. `RenderCharacter` transform + `Character`
   position) is wired and verified.
3. **Unverified effects (vs. the user's ear):** dynamite throw, dynamite landing, dynamite pickup, item pickup
   blip, walking footsteps. Only the explosion and building placement were confirmed.
4. **Hooks never observed firing** (rules not written; need a targeted playtest): jetpack
   (`CharacterJetpack.consumeFuelEventCallback` — probably locked tech), grapple hook, critter pick-up/interaction,
   sector/exploration unlock, research queue, drill bot place/interact/remove, water tool, train horn/collision,
   orbital weapon, spaceship purchase, item drop, upgrade, toggle buildable, swimming, explosive detonator.
5. **Footstep feel** is a guess (`0.06..0.16`, 260 ms throttle from a 59 Hz hook). No left/right alternation, no
   sprint ladder beyond `speedToUse`. Confirm or tune; consider removing footsteps if too noisy at scale.
6. **Noise hook still selected:** `DroneMinerGO.notifyAboutDroneTakeOff` stays in the 42 hooks (unmapped) — remove
   from the `--ids` list on the next gen.
7. **LhNative transport untested on the vest** (0.2.0-beta): compiles for all three variants, `tools/lhfx-validate`
   8/8 OK, official `lh_validate_manifest.py` OK in CI; the first run that must be verified is a Player session
   with `DebugLog=true`, checking `[LH Native] active game -> pc-FOUNDRY`, `transport sending to udp://127.0.0.1:19800+shm`,
   `[fx] rule#N ... -> N packet(s)` and that the vest reacts. The legacy `TrueGear` variant
   (`dist/FoundryEventTap-0.2.0-beta-truegear.dll`) builds but has never been play-tested either.
8. **Co-op / multiplayer** not considered: `characterHash` is not captured, so events cannot be attributed to the
   local player vs. another player.
9. **Beta status:** version `0.2.0-beta` is a normal (non-prerelease) GitHub release on purpose — the catalogue
   sync reads `/releases/latest`, which excludes GitHub prereleases. Drop the `-beta` suffix in 0.3.0.
10. Catalogue PR (`LibreHaptics/LibreHaptics-Catalog` `sources.json`) is prepared but not opened yet
    (manifest id is `pc-FOUNDRY`, protocol `LH Native`, repo `Kiessar/librehaptics-mod-FOUNDRY`).
11. `.lhfxpack` override not built yet: creates one in the Player's `user_overrides/` with `target_game_id: "pc-FOUNDRY"`..

# ZombieRot — CLAUDE.md (source of truth)

Read this whole file before touching code. It was rewritten in Dec 2026 to match the code as of the
Sep 2026 launch pass (commit `4b44b1e`). **If this file and the code disagree, the code wins — then fix
this file in the same change.** `ROADMAP.md` and `PROGRESSION_DESIGN.md` are historical (earlier pivots)
and mostly wrong now; `MAPS.md` is right about building maps but stale about difficulty/unlocks.

---

## 0. What this is

**ZombieRot** is a third-person, drop-in co-op zombie **wave shooter** on Roblox, built as **two places**
in one experience (a LOBBY place and a GAME place) that share one saved profile.

**The loop:** party up in the lobby → PLAY teleports you into a world → endless waves that get harder
forever → every wave break the **EVENT ROLLER** (a slot-machine reel, top-center) locks in a modifier for
the whole next wave (Blood Moon, Fog, Meteors, Blizzard, …) → Coins bank to your profile live as you kill
→ dying drops you into spectate; a **team wipe ends the run** → back in the lobby, spend Coins on **gun
crates**, level up to unlock guns and worlds for free → go again, push deeper.

**Who does what**
- **Claude writes all code**, including all UI (built in code from `UITheme` / `LobbyLook`).
- **The owner** builds the maps and every 3D model in Studio, uploads sounds/animations, creates the
  Creator Hub items (badges, developer products, gamepasses), and publishes. Code finds the owner's stuff
  by **CollectionService tag or agreed name only** (§9), never by hardcoded part references.

**State:** feature-complete for launch, not yet earning — product and badge ids are still `0` (§13).

---

## 1. Working rules (how to work in this repo)

**Talking to the owner**
- The owner writes short, casual messages. Answer in plain language, short. Say what changed, why, and
  exactly how to test it in Studio. No walls of jargon.
- **Mock first** for anything visual or any big design change: make an HTML preview, get a yes, then
  build it in Luau. Don't build big features unasked — propose, then build on approval.
- Keep usage lean: no multi-agent workflows or swarms of subagents unless the owner asks.
- If a question/choice tool errors, just list the options in plain text.

**Git**
- Work on `claude/holdout-build-specification-49n5cy` — it is the repo's default **and only** branch
  (so there are no PRs; nothing to PR against). Commit each verified change with a clear message and push.
- Never force-push, rebase shared history, or delete branches.
- **Never put Roblox asset ids or AI model ids in commit messages, PR text, or code comments** (the
  standard `Co-Authored-By` trailer is fine). Asset ids belong only as values in config files
  (`SoundConfig`, `AnimationConfig`, product/badge id fields).

**Verification gate (mandatory before every commit)**
- Compile **every touched `.lua` file**: `luau-compile <file> > /dev/null` (no output = OK).
- For new code, also run `luau-analyze <file>` and scan for *unknown global* warnings. Ignore Roblox
  globals (`game workspace script Enum Instance Vector3 Vector2 CFrame Color3 UDim UDim2 Font TweenInfo
  RaycastParams OverlapParams task typeof warn print tick Random NumberSequence ColorSequence`, …) and
  type noise from Instance APIs. A genuinely unknown name is a bug (usually a typo or an out-of-scope local).
- Tools: if `luau-compile` isn't on PATH, download the Luau release zip for your OS from
  `github.com/luau-lang/luau/releases` (0.686 is known-good; Windows = `luau-windows.zip`) and unzip it
  **outside the repo** (e.g. `%USERPROFILE%\luau`). Don't commit binaries.
- Re-read your own diff before committing. Look for: locals used before they're declared, the 200-local
  ceiling (§4), a value changed in one place but not its hand-mirror (§5), remotes without validation.

**Roblox Studio MCP (when connected)**
- Use it to **look and test**: read the Explorer (tags, model structure, map layout), read Output during
  a playtest, run read-only snippets to check state.
- **Don't edit Rojo-managed scripts through Studio** — Rojo overwrites them on the next sync and git never
  sees the change. All code changes go into the repo files.
- Ask before changing the owner's map/models/Workspace through the MCP; that's their work.

**Running it**
- Game place: `rojo serve` (port 34872) → connect from the game place in Studio.
- Lobby place: `rojo serve lobby.project.json --port 34873` → connect from the lobby place in Studio.
- Rojo syncing ≠ shipping. **To ship, the owner Publishes both places** from Studio. The LOBBY is the
  experience's start place (`Places.lua`).
- Teleports between places don't work in Studio — each place is tested on its own; the game place runs a
  normal run in Studio with the default map.

---

## 2. The shipped game, in detail

**Waves.** Endless. Count, HP and speed scale every wave (formulas in §8). 8-second break between waves
(`RoundBreakSeconds`). A boss every `BossEvery` (10) waves, cycling `BossRoster`
(`boss` → `lumberjack` → `necromancer`). New enemy types announce themselves the first time they appear;
dangerous types get a colored threat outline (`ZombieOutlineController`).

**The Event Roller** (`EventService` server, `EventWheelController` client). Every wave break the server
rolls next wave's event from `GameConfig.Events.Weights` (per-event weights, roughly % on wave 1; `calm`
thins by `CalmDecayPerWave` down to `CalmMin`). `EventSpin` fires in **two stages** — odds at spin start,
then `{lock = outcome}` at half-spin — so the result can't be datamined early. The reel scrolls event
names with live % odds and settles on the winner in its color (`EventLook` = names + colors, one source of
truth for the reel and the HUD chip). The event lasts the **whole wave**:

| Key | What it does |
|---|---|
| `calm` | Normal wave. |
| `fog` | Thick fog all wave. |
| `rain` | Pure weather, mood only. |
| `meteors` | Telegraphed meteor strikes near players all wave; crush zombies too. |
| `bombsquad` | A share of spawns are bomb zombies whose blasts chain. |
| `blizzard` | White-out; zombies slow, players slow **more**. |
| `bloodmoon` | Red sky, ×1.35 zombie speed, ×2 Coins per kill. |
| `lightning` | Bolts kill zombies inside blue circles (kite them in). Never hurts players. |
| `acidrain` | Acid puddles that burn players standing in them. |
| `hounds` | A share of spawns are sprinting Bloodhounds. |
| `purge` | ×3 zombie count, nothing special. |
| `bodyguards` | Two brutes guard a coin pile; kill both → every player gets `GuardCoins`. |
| `goldrush` | ×5 Coins per kill, ×1.75 zombie HP. |
| `apocalypse` | Meteors + acid rain + tremors at once, ×3 Coins. |
| `godmode` | Players take zero damage all wave. |

Add an event = a row in `EventService` `OUTCOMES` + a weight in `GameConfig.Events.Weights` + a row in
`EventLook` (+ client FX in `RunEventController` / `WorldVFXController` if it needs visuals).

**Combat.** Server-authoritative hitscan with **auto-aim**: a shot targets the closest zombie in a
`ArcDegrees` cone within `ArcRange`, with range falloff. **No ammo, no reload** — guns fire forever,
capped by fire rate (token bucket). Guns can pierce, splash (`aoe`), pin, chill/shatter (see
`WeaponConfig`). Headshots via the zombie's `Head` part. Third-person only (first person was removed).
Autofire toggle (T); on phones Autofire defaults on and there are FIRE / RUN / USE touch buttons.

**Coins (the persistent currency).** Banked to the profile **live**: `LobbyMoneyPerKill` (2) per kill,
`LobbyMoneyPerWave` (50) per wave. Multipliers stack: event mult (Blood Moon/Gold Rush/Apocalypse),
2x Coins gamepass, Scavenger class, and the **friend bonus** (`FriendCoinMult` ×1.25 when a Roblox
friend is in the server). Every 10th wave cleared drops a random-rarity **crate** to each player.

**Death.** At 0 HP you die and **spectate** teammates. When everyone is dead the run holds for
`ReviveGraceSeconds` — a **Robux revive** buys back in; otherwise the run ends, is banked, and everyone
teleports to the lobby. **Skip Wave** (Robux) clears the current wave. Leaving mid-run banks the run too.

**Guns & unlocks.** Guns unlock **free at account level** (`WeaponConfig` unlock ladder; granted on load
by `GunShopService`). **Crates** (bought with Coins in the lobby, or dropped in runs) roll a gun by rarity:
an unowned gun is yours early, a **duplicate converts to Coins**, and pity forces a legendary within
`PityEvery` opens. Players equip **2 guns** in the lobby. The Ray Gun is the top-tier wonder weapon.

**Worlds = difficulty.** `forest` (zombies dig out of graves) and `islands` (zombies rise from the ocean,
×1.3 HP/damage). Unlock by account level (`WorldUnlockLevel`); currently `AllWorldsOpen = true`. There is
no Easy…Nightmare ladder anymore.

**Meta.** Account XP is kill-weighted (`ProgressionConfig`); level gates guns and worlds. **Classes**
(Soldier / Juggernaut / Runner / Scavenger — passive kits, picked in the lobby). **Titles** (trophies
earned in-game, equipped in the lobby, shown on the overhead tag). Best wave + wins on a global board.

**Lobby.** Walkable hub: party pads (`LoadingZone*` parts) with a host setup menu and countdown, squads,
a rotating crate shop, an Exclusive Shop (Robux), a daily wheel, daily quests, the locker (guns / titles /
crates with a CS:GO-style reel), class showcase, settings, a first-join pointer tour, a run-recap card, an
INVITE button, a WHAT'S NEW sign, and the global best-wave board.

**Launch pass (Sep 2026).** Roblox **AnalyticsService** funnels (`TelemetryService` in-game, `LAUNCH`
table in the lobby): an onboarding ladder shared by both places, a per-run funnel, Coin economy events,
`run_end`. **Badges** (`GameConfig.BadgeIds` + `LAUNCH.Badges`). **PolicyService** gate: players who can't
buy paid random items get Coins instead of paid crates/re-spins (fails closed). **Touch controls.**

---

## 3. Architecture

**Two places, two Rojo projects**
| Place | Project file | Source | Shape |
|---|---|---|---|
| GAME | `default.project.json` | `src/` | Modular: Services + Controllers + shared Config/Modules |
| LOBBY | `lobby.project.json` | `lobby-src/` | Three big scripts: `LobbyServer.server.lua`, `LobbyClient.client.lua`, `LobbyExtras.client.lua` |

The lobby **cannot `require` the game's `src/` modules** (different place). Anything both places need is
copied by hand (§5). `src/ReplicatedStorage/Shared/Modules/LobbyLook.lua` is the reverse: the lobby's
look, ported so the game's UI matches.

**Game boot.** `init.server.lua` builds every remote (`Remotes.Init()`), then starts services in
`START_ORDER` (Data → Security → PlayerState → Match → Combat → Zombie → Points → WeaponModel), then any
other `*Service` module automatically. `init.client.lua` auto-starts every Controller. Each Service /
Controller is a ModuleScript returning a table with `.Start()`. A failing `Start()` is caught and logged.

**Remotes.** Game: every remote is declared in `Shared/Modules/Remotes.lua` (`DEFINITIONS`) and fetched
with `Remotes.Get(name)`. Lobby: remotes are made with `mk(...)` in LobbyServer's `REMOTES` section.

**Persistence (one shared save).** Both places read/write DataStore `PlayerData_v2`, key
`Player_<userId>`. Each place writes **only its own list of fields** inside `UpdateAsync` and leaves every
other field in the save untouched:
- Game: `DataService.GAME_OWNED_FIELDS` — `xp level bestWave wins completed stats cosmetics settings
  lobbyMoney cases ownedWeapons redeemed titlesOwned pendingRunSummary` (+ `dataVersion`).
- Lobby: the field list in LobbyServer's `persist()` — `ownedWeapons loadout cases lobbyMoney settings
  redeemed shop wheel quests pity starter vipDay receipts class titleEquipped tutDone onboard
  lastRunSummaryId` (+ legacy `potions gunLevels gunCopies selectedWeapon`).
- Fields on both lists (Coins, crates, owned guns, codes, settings) are safe because a player is only ever
  in one place: each place loads fresh on arrival and saves before teleporting out.
- **Adding a profile field: add it to the write list of every place that changes it.** A field on neither
  list is never saved; a field one place changes but doesn't list gets lost. Bumping `STORE_NAME` wipes
  everyone (change it in both places).

**Run handoff.** Lobby PLAY → party teleports with TeleportData `{ map = ... }` → game re-validates the
world (falls back to `DefaultMap` if locked) → run plays → `MatchService.bankRun` saves and stamps a
server-made `pendingRunSummary` → teleport back → the lobby consumes it once (dedup by
`lastRunSummaryId`) for quests and the recap card. The lobby never trusts TeleportData for rewards.

**Server-authoritative, always.** Clients send intent only (fire direction, "equip", "buy"). The server
owns HP, damage, kills, Coins, XP, waves, every purchase and roll.

**HUD corner grammar (both places must match):** left = money (coins pill) · right = people + progress
(party, LVL/XP — never buttons) · bottom-center = actions (hotbar / dock) · top-center = status (wave
strip, event chip, squad). New UI goes in the corner its meaning belongs to.

---

## 4. Hard limits — read before editing the lobby

- **Luau allows ~200 locals per function, and a script's top level counts.**
  - `LobbyClient.client.lua` (~7,000 lines) is **at the ceiling**. New file-scope values go on the `LC`
    table, never new top-level `local`s. New lobby client features go in **`LobbyExtras.client.lua`** (or a
    new script added to `lobby.project.json`).
  - `LobbyServer.server.lua` (~3,500 lines, ~184 top-level locals) → new stuff goes on the **`LAUNCH`**
    table.
  - Symptom of breaking this: the whole script fails to compile ("Out of local registers").
- **Declaration order matters** in these giant scripts: a function that references a local declared
  further down captures `nil`. This has caused real bugs (the locker once wouldn't open).
- **Biggest tech debt:** split both lobby giants into ModuleScripts. That needs `lobby.project.json`
  changes and a careful, owner-approved pass of its own — don't start it in the middle of a feature.

---

## 5. Hand-mirrored values — change BOTH places

| Thing | Game (`src/`) | Lobby (`lobby-src/`) |
|---|---|---|
| Place ids | `Config/Places.lua` | `LobbyServer` CONFIG (`GAME_PLACE_ID`) |
| DataStore name | `DataService` `STORE_NAME` | `LobbyServer` `STORE_NAME` |
| Worlds + unlock levels + all-open flag | `GameConfig.Worlds / WorldUnlockLevel / AllWorldsOpen` | `LobbyServer` `WORLDS / WORLD_UNLOCK_LEVEL / ALL_WORLDS_OPEN` |
| Gun names/stats/rarity + unlock ladder | `Config/WeaponConfig.lua` | `LobbyServer` INVENTORY CATALOG + ACCOUNT-LEVEL GUN UNLOCKS |
| XP → level curve | `Config/ProgressionConfig.lua` | `LobbyServer` PROGRESSION + `LobbyClient` level math |
| Classes | `Config/ClassConfig.lua` | `LobbyServer` CLASSES + `LobbyClient` CLASS SHOWCASE |
| Titles | `Config/TitleConfig.lua` | `LobbyServer` TITLES + `LobbyClient` TITLES |
| Gun level cap/curve (dormant) | `Config/GunLevelConfig.lua` | `LobbyServer` `GUNLEVELS` |
| Redeem codes | `CodeService` `CODES` | `LobbyServer` `CODES` |
| Gamepass ids | `GameConfig.Gamepass*` | `LobbyServer` GAMEPASSES / VIP |
| Coin bundle product ids | `GameConfig.CoinBundleProducts` | `LobbyServer` `SHOP.CoinBundles` |
| Theme colors | `Modules/UITheme.lua` | `LobbyClient` THEME (synced copy) |
| Badges | `GameConfig.BadgeIds` (6) | `LAUNCH.Badges` (2) — different badges, same setup |

---

## 6. File map

**Game server — `src/ServerScriptService/Server/Services/`**
| Service | Job |
|---|---|
| `DataService` | The only module that touches the saved profile; merge-saves `GAME_OWNED_FIELDS`. |
| `SecurityService` | Token-bucket rate limits + validation helpers (`Allow`, `OriginNearPlayer`, `IsValidDirection`, `IsFiniteVector3`, `IsAlive`). |
| `PlayerStateService` | Server-owned HP, regen, sprint stamina, move speed; `Damage()` is the only HP writer. |
| `MatchService` | **Core.** Run lifecycle, wave loop, team wipe / revive grace, banking, teleport back. |
| `EventService` | The event roller + every event's server logic. |
| `ZombieService` | Spawning, AI, scaling, pooling, caps, bosses, emerge (grave/water), corpses (~2,800 lines). |
| `CombatService` | Validated fire → server raycast/auto-aim → damage, pierce, AoE, kills. |
| `ProgressionService` | XP, best wave, live Coin grants (all multipliers incl. friend bonus). |
| `GunShopService` | Grants level-unlocked guns. (No shop — name is historical.) |
| `GameInventoryService` | In-game view of the lobby inventory (loadout, crates) + wave crate drops. |
| `WeaponModelService` | Welds the equipped gun model into the hand; publishes `GunDisplay` clones for UI. |
| `MapService` | Clones the chosen world's map into Workspace as `ActiveMap`. |
| `ProductService` | The single `ProcessReceipt` (Skip Wave, Revive, coin bundles). |
| `TelemetryService` | Budgeted, pcall'd AnalyticsService wrapper. |
| `BadgeAwardService` | Wave / event badges. |
| `TitleService` | Grants title trophies. |
| `PlayerTagService` | Overhead "N WINS / LVL n" tag + leaderboard column. |
| `CodeService` | In-game redeem codes. |
| `SoundFXService` | Broadcasts named sound events (clients play them); saves volume settings. |
| `PointsService`, `TrapService` | Legacy in-run points + buyable traps (§12). |

**Game client — `src/StarterPlayer/StarterPlayerScripts/Client/Controllers/`**
- Input & aim: `InputController` (the single fire loop), `AimController`, `AutoShootController`,
  `CameraController`, `CrosshairController`, `TouchControlsController`.
- HUD: `HUDController` (coins, wave strip, event chip, dock), `HotbarController`, `PartyHUDController`,
  `BossController`, `SettingsController`, `GunShopController` (only the NEW GUN UNLOCKED banner).
- Event roller & weather: `EventWheelController`, `RunEventController`, `WorldVFXController`,
  `AmbianceController`, `WindController`.
- Feel: `CombatFeedbackController` (tracers, muzzle flash, impacts, hitmarker), `DamageNumberController`,
  `HealthFeedbackController`, `CoinDropController`, `SoundController`.
- Zombies: `ZombieAnimController` (procedural animation), `ZombieOutlineController` (pooled highlights).
- Other: `SpectateController`, `CharacterAnimController`, `AssetPreloadController`, `TitleFXController`,
  `TrapController`.

**Shared — `src/ReplicatedStorage/Shared/`**
- `Config/`: `GameConfig` (the difficulty + economy brain), `WeaponConfig`, `ZombieConfig`,
  `ProgressionConfig`, `ClassConfig`, `TitleConfig`, `EventLook`, `SoundConfig`, `AnimationConfig`,
  `GunLevelConfig`, `BuffConfig` (only its rarity colors are used), `Places`.
- `Modules/`: `Remotes`, `Util`, `UITheme` (design system), `LobbyLook` (lobby builders), `GunViewport`,
  `SpawnZones` (no-spawn volumes), `UIFocus`.

**Lobby — `lobby-src/`** (grep the `-- ===== NAME =====` banners to jump around)
- `LobbyServer.server.lua`: CONFIG · INVENTORY CATALOG · ACCOUNT-LEVEL GUN UNLOCKS · CLASSES · GUN LEVELS ·
  SHOP · DAILY WHEEL · REDEEM CODES · REMOTES · LAUNCH PASS · PROFILE · DAILY QUESTS · ON-BODY GUNS ·
  PROGRESSION · RATE LIMITING · INVENTORY / SHOP HANDLERS · SQUADS · PARTY PADS · SHOP ZONE · TICK ·
  OVERHEAD TAG · TITLES · VIP GAMEPASS · LIFECYCLE · GLOBAL BEST-WAVE LEADERBOARD.
- `LobbyClient.client.lua`: TITLES · THEME · SOUND · 3D GUN PREVIEWS · INVENTORY / LOCKER · THE DOCK ·
  CASE-OPENING REEL · EXCLUSIVE SHOP · CLASS SHOWCASE · LEADERBOARD · SETTINGS · SQUAD · DAILY QUESTS ·
  ACCOUNT LEVEL / XP BAR · FIRST-JOIN POINTER TOUR · PAD GUIDE TRAIL · MOBILE POPUP FOCUS · TITLE FX.
- `LobbyExtras.client.lua`: INVITE button, RUN RECAP card, WHAT'S NEW sign (edit the `UPDATES` table at
  the top for each update).

---

## 7. Coding conventions (hard requirements)

1. **Complete, working code.** No stubs, no `-- TODO`, no half-finished functions.
2. **Tunables at the top** of each module (`-- ===== TUNABLES =====`).
3. **`-- NEW:` / `-- CHANGED:`** markers on meaningful edits to existing files.
4. **Data-driven.** Content lives in `Config/`. Adding a weapon / zombie / event / class = a table entry,
   not a logic edit.
5. **Server-authoritative + validated by default** (§10).
6. **One Service / Controller per file** (game place).
7. `--!strict` on config + shared modules; `--!nonstrict` on services where Instance typing fights back.
8. **Tolerate missing owner content.** Blank sound/animation ids, missing models or tags must degrade
   gracefully (skip, fall back, warn once) — never error.
9. **Tuning = config edits only.** Feel/difficulty/economy changes go in `GameConfig` & friends, never in
   service logic.

---

## 8. Formulas (server computes all of it)

```
ZOMBIES this wave = clamp(floor(BaseZombiesPerRound × RoundZombieGrowth^(wave-1)
                         × (1 + (players-1) × PlayerCountScale)), 1, MaxZombiesPerWave)   [× event count mult]
ZOMBIE HP    = floor(ZombieBaseHealth × ZombieHealthGrowth^(wave-1) × type.healthMult
                     × WaveMult × world.mult × event HP mult)
ZOMBIE SPEED = (ZombieBaseSpeed + ZombieSpeedPerRound × (wave-1)) × type.speedMult × world.speedMult
               [× event speed mult], capped at ZombieMaxSpeed
DAMAGE/hit   = gun damage (× headshotMult on head) × range falloff × class damageMult
COINS        = LobbyMoneyPerKill per kill, LobbyMoneyPerWave per wave
               × event mult × 2x gamepass × class coinsMult × FriendCoinMult
```

---

## 9. Map & model contract (how code finds the owner's stuff)

**Game place — tags (CollectionService) and names**
| What | How code finds it | Notes |
|---|---|---|
| A world's map | Model/Folder named `<world>Map` (e.g. `ForestMap`) **or** tagged `Map` with String attribute `World` | Keep templates in ServerStorage; `MapService` clones one in as `ActiveMap`. |
| Player spawn | A `SpawnLocation` inside the map | Native Roblox spawning. |
| Zombie spawns | Parts tagged `ZombieSpawn` | Used when the world has `useSpawnPoints = true` (islands). Forest spawns in a ring around players. |
| No-spawn areas | Parts tagged `NoSpawn`, or any part under a folder named `Fog` | `SpawnZones` keep-out boxes. |
| Zombie models | Model tagged `ZombieTemplate`, **named a ZombieConfig type id** (else it's the default) | Needs `Humanoid`, `HumanoidRootPart`/PrimaryPart, and a part named `Head`. |
| Gun models | Model tagged `WeaponModel`, **named the weapon id** (e.g. `pistol`) | Needs a `Handle` part (or PrimaryPart); optional `Grip` attribute. Gun models must exist in BOTH places. |
| Meteors | Models in `ReplicatedStorage > Assets > Meteors` | Used by the meteor event. |
| Traps (legacy) | Parts tagged `Trap` + attributes | See `TrapService` header. |

**Lobby place — names and tags**
- A `SpawnLocation`; party pads = Parts named `LoadingZone…` (size = trigger volume); `ShopZone` part in
  front of the shop stall; gun models tagged `WeaponModel`; any flat part tagged `UpdateBoard` becomes the
  WHAT'S NEW sign (optional `Face` attribute picks the side).

See `MAPS.md` for step-by-step map building (ignore its difficulty / "beat Nightmare" unlock talk).

---

## 10. Security (every remote)

1. Client sends intent only; never trust client damage, kills, Coins, positions or purchase results.
2. Validate every remote: argument types, finite numbers, sane ranges, owns/can-afford/is-allowed, and
   that the action is legal *right now*.
3. Combat: server raycasts from a **validated origin** (near the real player) with a sane direction;
   fire rate enforced by the `SecurityService` token bucket.
4. Rate-limit every client remote (`GameConfig.RateLimits`; the lobby has its own token buckets).
5. Profile writes go through `DataService` (game) / `persist()` (lobby) only.
6. Robux: grants happen only in `ProcessReceipt` (`ProductService` / the lobby's handler), idempotently.
   Paid random items respect the PolicyService gate.

---

## 11. Performance (hordes)

- Hard cap `MaxAliveZombies` (80); owed zombies stream in as others die. Per-wave cap `MaxZombiesPerWave`.
- Staggered AI (`ZombieAITickRate`), sparse pathing (`PathRecompute`) with steering between waypoints.
- Pooled zombie models (parked far below the map), pooled VFX emitters, pooled highlights (~31 max).
- Cached `RaycastParams` (rebuilt only when the roster changes) — never allocate per shot / per frame.
- Corpse budget: past the limit, corpses pool instantly with no ragdoll.
- Raycast on fire only. Client-side procedural zombie animation is distance-culled.
- Keep **StreamingEnabled OFF** (the code assumes the whole map is present on clients).

---

## 12. Legacy / dead code — leave it unless the owner asks

Invisible to players; removing it casually risks breaking saves or old clients.
- **Extraction**: `GameConfig.Extraction` (`Every = 0`) and the `ExtractWindow/Choice/Mult` remotes.
- **Down/revive tunables** in `GameConfig` (`BleedoutSeconds`, `ReviveSeconds`, …) — nothing reads them;
  death is spectate now.
- **`WeaponConfig.price`** — guns aren't bought.
- **Gun levels / copies** (`gunLevels`, `gunCopies`, `GunLevelConfig`, lobby `GUNLEVELS`) — no earn path;
  every gun stays level 1. `CombatService` still reads the level (harmless).
- **`PointsService` + `TrapService`** — in-run points with no HUD wallet; only traps spend them.
- **`BuffConfig`** — the power draft is gone; only `BuffConfig.Rarities` (names/colors) is used.
  `CombatService` still has crit code reading per-run buffs that nothing grants, so crits never happen
  (`GameConfig.CritBaseBonus` is unused in practice).
- **`SHOP.PackProducts`** in the lobby — legacy crate-pack ids.
- **Stale comments**: e.g. `EventService`'s header still mentions rarity tiers (the code uses per-event
  weights); `SpectateController`'s header still says "downed". Fix comments when you touch those files.
- **Removed for good** (don't resurrect without asking): doors, wall-buys, Pack-a-Punch, perks, Mystery
  Box, ammo/reload, first person, skins, the in-run locker, the power draft, the continuous horde, the
  difficulty ladder, flawless-wave streaks, kill-streak multipliers, supply drops, nests, potions.

---

## 13. Owner-side to-do before launch

- **Developer products** (Creator Hub → Monetization): paste ids into `GameConfig.SkipWaveProductId`,
  `ReviveProductId`, `CoinBundleProducts` (and the same 4 bundles in the lobby's `SHOP.CoinBundles`), plus
  the lobby's `SHOP.RobuxProducts`, `StarterProductId`, `RespinProductId`. All `0` today.
- **Badges**: create 8; paste into `GameConfig.BadgeIds` (6) and `LAUNCH.Badges` (2).
- **Sounds**: `SoundConfig` `Attack_normal` / `Death_normal` are blank.
- **Animations**: `AnimationConfig` zombie `Walk/Attack/Death` are blank (procedural animation covers it).
- **Models**: hound, remaining guns, crates; tag an `UpdateBoard` part in the lobby.
- **Creator Hub page**: icon, thumbnails, description, maturity questionnaire.
- Watch Output on the first live session for `[TelemetryService]`, `[LobbyServer] analytics`,
  `[BadgeAwardService]` warnings — those APIs can't be exercised in Studio.

---

## 14. What's next (suggested order — confirm with the owner)

1. **Health pass:** split `LobbyClient` / `LobbyServer` into modules; full bug audit; fix stale comments.
2. **Combat feel:** screen shake, hitstop, headshot pops, bigger gore, sound — the never-finished pass.
3. **Content from data:** once live, use Creator Hub analytics (onboarding + run funnels) to decide what
   to fix or add next.

---

## 15. Quick-tune cheat sheet

- Too easy / too hard → `GameConfig` growth values, `WaveMult`, world `mult/speedMult`.
- Server lag with hordes → lower `MaxAliveZombies`, raise `ZombieAITickRate` / `PathRecompute`.
- Guns weak/strong → `WeaponConfig` damage / fireRate; auto-aim → `ArcDegrees` / `ArcRange`; falloff →
  `Falloff*`.
- Economy → `LobbyMoneyPerKill/PerWave`, event coin mults, crate prices + gun weights in `LobbyServer` SHOP.
- Event frequency → `GameConfig.Events.Weights`, `CalmDecayPerWave`, `CalmMin`.
- Enemy mix → `ZombieConfig` `spawnWeight` / `minRound`.
- Progression speed → `ProgressionConfig` (and mirror the curve in the lobby, §5).

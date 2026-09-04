# How bots work in the Quake II rerelease

Why nav files matter, who consumes them, and what is and is not modifiable. Established by reading the open game DLL source, profiling the shipped binaries, and reading the engine's own runtime log.

## Three layers

**1. The open-source game DLL** (`quake2-rerelease-dll`) contains a `bots/` directory of roughly 970 lines that holds **no AI whatsoever**:

| file | role |
|------|------|
| `bot_utils.cpp` | `Entity_UpdateState()` fills `edict_t::sv` - a `sv_entity_t`, commented in `game.h` as *"Used by AI/Tools on the engine side"* - for every entity every frame. First sighting of an entity calls `gi.Bot_RegisterEdict()`; `G_FreeEdict` calls `gi.Bot_UnRegisterEdict()`. |
| `bot_exports.cpp` | six functions the **engine calls into the DLL**: `Bot_SetWeapon`, `Bot_TriggerEdict`, `Bot_UseItem`, `Bot_GetItemID`, `Edict_ForceLookAtPoint`, `Bot_PickedUpItem`. |
| `bot_think.cpp` | `Bot_BeginFrame` / `Bot_EndFrame` - **empty stubs**, called per bot from `ClientBeginServerFrame` and `ClientEndServerFrame`. Mod hook points. |
| `bot_debug.cpp` | cheat-gated debug driver for the engine's goal API. |

Nothing there picks goals, aims, paths, or builds usercmds.

**2. The API boundary.** `game_import_t` in `game.h` is the whole of what the DLL may ask of the bot system:

```c
void (*Bot_RegisterEdict)(const edict_t*);
void (*Bot_UnRegisterEdict)(const edict_t*);
GoalReturnCode (*Bot_MoveToPoint)(const edict_t* bot, gvec3_cref_t point, float tol);
GoalReturnCode (*Bot_FollowActor)(const edict_t* bot, const edict_t* actor);
bool (*GetPathToGoal)(const PathRequest&, PathInfo&);
```

`GetPathToGoal` is **also what monsters use** (`m_move.cpp`, `g_monster.cpp`, `g_items.cpp`, `g_target.cpp`), so nav data serves monster pathing too, not only bots.

**3. The closed-source engine** `quake2ex_steam.exe` holds the actual AI. RTTI strings in the binary name it plainly:

* `qxBotGoal_` `Roam, KillTarget, SecureWeapon, SecurePowerItem, CaptureFlag, DefendFlag, DeliverFlag, ReturnFlag, KillFlagCarrier, CampEnemyBase, CarrierRoamBase, Escort, MoveToPoint, ForceMoveToPoint, BaseObjectiveGoal`
* `qxBotMoveState_` `Normal, Ladder, Elevator, Teleport, Train, Pusher, BarrierJump, LongJump, RocketJump, PivotAndJump, WalkOffLedge`
* `qxBotEvent`, a "Bot Entity Manager", a "Nav Manager", and a full `qxNavEditorState_*` in-game nav editor.

There is **no separate bot library**. The only other binaries in the install directory are SDL2, Steam and PlayFab/Party.

Bot chat bypasses the DLL entirely: `svc_bot_chat` (`game.h`) is never written by any DLL code - the engine sends it.

## What is actually open

Bot behaviour is data-driven from plain text in `baseq2/pak0.pak`:

```
bots/characters.txt      bots/chats.txt        bots/dangers.txt
bots/game_rules.txt      bots/interactables.txt bots/items.txt
bots/monsters.txt        bots/teams.txt        bots/weapons.txt
bots/settings_PC.txt     bots/settings_Consoles.txt  bots/settings_Nintendo.txt
bots/navigation/<map>.nav        (174 files: stock maps, q64/, test/)
```

These load through the ordinary pak filesystem, so **a mod gamedir can override any of them** - confirmed in practice: dropping a modified `game_rules.txt` into a mod gamedir's `bots/` changed the engine's count from `Found 7 Game Settings` to `Found 8`.

`settings_PC.txt` is the per-skill tuning (aiming spring stiffness and damping, sight/decay times, combat and movement toggles, respawn delays). `bot_reloadsettings` re-reads the lot at runtime.

## Engine console surface

Commands: `addbot`, `kickbot`, `nav_save`.

The cvars, grouped, because the grouping is the interesting part:

| group | cvars |
|-------|-------|
| behaviour | `bots`, `bot_skill`, `bot_pause`, `bot_chat_enable`, `bot_stuffcmd`, `bot_reloadsettings`, `bot_crouch_force` |
| switch a faculty off | `bot_input_disable` ("Bots Can't Apply Any Inputs To The Game"), `bot_move_disable`, `bot_jump_disable`, `bot_weapons_disable`, `bot_senses_disabled`, `bot_aim_disabled` |
| debug | `bot_aim_instant`, `bot_aim_debug`, `bot_move_debug`, `bot_num_debug`, `bot_game_debug`, `bot_debug_notarget` |

The "switch a faculty off" group matters beyond debugging: `bot_input_disable` and `bot_pause` are what would silence the engine AI if a mod ever wanted to drive an engine-created bot itself - the escape hatch [DECISION](https://github.com/Niehztog/kexnav/wiki/DECISION#if-a-is-ever-revisited) records.

The nav editor requires cheats (`BotSystems: Cheats Must Be Enabled To Run Nav Editor!`) and is how Nightdive authored the shipped files - node by node, by hand. That manual process is the thing this project exists to replace.

## Reading the engine's mind

The engine writes a timestamped log that is the fastest way to check what it did, without asking anyone to paste a console:

```
/mnt/c/Users/<you>/Saved Games/Nightdive Studios/Quake II/stdout.txt
```

Useful signals:

| line | tells you |
|------|-----------|
| `Nav Manager: Loading N Nav Nodes/Links/Traversals` | a nav loaded, with counts to check a generator against |
| `Nav Manager: Using Nav Heuristic of X` | the header float |
| `Nav Manager: Attempting To Load Version N Navigation File ...` | version acceptance |
| `Nav Manager: Couldn't Open Navigation File '...' For Map ...` | no nav data for this map |
| `Nav Manager: '{}' Is Not A Valid Navigation File!` | rejected file - what a bad generator output looks like |
| `Settings Manager: Found N Game Settings` | whether a gamedir data override was picked up |
| `Bot Entity Manager: Tracking N Players \| ... Items \| ...` | the DLL's `Entity_UpdateState` reaching the AI |
| `Added packfile ...` | filesystem search order; mod paks are added after `baseq2` |

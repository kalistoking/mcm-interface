# D. Hooks, capabilities, registries, module data

## D.1 Two kinds of hooks
1. **Script hook families**: the virtuals of the script classes a module derives from (`WorldScript`, `PlayerScript`, `UnitScript`, ...). Their enumerators are generated from `src/game/Mcm/WorldHooks.inc` (13), `PlayerHooks.inc` (41: `PLAYERHOOK_IS_MANAGED_BOT` and `PLAYERHOOK_GET_BOT_ROLES` were appended at 1.67; the core's LFG role check calls them since 1.79), `UnitHooks.inc` (12), `ServerHooks.inc` (6); a script object names the hooks it uses when it registers (e.g. `WorldScript("x", { WORLDHOOK_ON_STARTUP })`). Order and names are ABI: they are in the strict fingerprint (B.3). Adding a virtual to one of these classes is a major change.
2. **Extension hook** `OnMcmHook`: one virtual on `ScriptObject`, one id space, size-prefixed argument structs. Every new hook since 1.0 is an id here, never a new virtual.

## D.2 The extension hook contract (`src/game/Mcm/McmHooks.h`)

    virtual bool ScriptObject::OnMcmHook(uint32 id, McmHookArgs const* args);   // default: false ("not mine")
    struct McmHookArgs { uint32_t size; uint32_t id; };                       // every args struct starts with it

- `size` is `sizeof` of the struct the **core** built. A newer core appends fields and never reorders; a module reads a field only when `size` covers it.
- A module answers `false` for an id it does not know; the core then does its default.
- Ids are append-only; adding one is a minor change, changing the meaning of one is a major change.
- The return value means "I handled it"; what the core does with it is part of each hook's row below. Most hooks ignore it and read the out fields instead.
- The args are sent to every registered `WorldScript` (`McmFireHook`).
- Out fields: the pointer is `const`-typed, but the core passes a non-const local; modules write out fields through a `const_cast` of the args (the reference modules do). See G, decision M3.
- **Guarded hooks** (id 16 and every later id): the core builds and sends the args only after a module called the exported `McmWantHook(id)` while registering (before the world started; refused after the seal). Without one the call site costs one array read (`McmHookWanted`, limit `MCM_HOOK_WANT_LIMIT` = 256). Every out field starts at the core's own value or 0, and 0 / unchanged means "the core does what it did before the hook existed". `McmHookInit` zeroes the struct and sets `size` and `id`.
- **Veto hooks**: a `result` / `veto` / `skip` / `no_*` field != 0 stops what the core was about to do. For the veto hooks from id 17 on, the module has told the client what it needs to know; the core sends nothing more (header rule above id 17).
- Hooks 1-15 are unguarded: sent to every world script whenever the event happens.

## D.3 Hook table 1..62
Fields list the struct members after `size, id`. "in/out" = the core fills the field and uses what the module leaves there.

| id | name | struct | fields | stage / veto semantics | fired |
|---|---|---|---|---|---|
| 1 | `MCM_HOOK_WORLD_STARTED` | `McmHookWorldStarted` | `world_scripts` | notification; return value counted and logged (`MCM hook 1: ...`) | once, after every `OnStartup`, right before the registries are sealed |
| 2 | `MCM_HOOK_SPELL_HIT_UNIT` | `McmHookSpellHitUnit` | `caster`, `target`, `spell_info` | notification; return ignored | a spell cast by a player hits another player (no miss) |
| 3 | `MCM_HOOK_PLAYER_EXPLORE_AREA` | `McmHookPlayerExploreArea` | `player`, `area_id`, `explore_flag` | notification | a player uncovers a new area |
| 4 | `MCM_HOOK_OBJECT_SCALE` | `McmHookObjectScale` | `object`, `scale` in/out | module may change the scale | before a creature or game object (not yet in the world) takes its scale |
| 5 | `MCM_HOOK_WAYPOINT_MOVE_OPTIONS` | `McmHookWaypointMoveOptions` | `creature`, `path_origin`, `point_id`, `move_options` in/out | module may change the `MOVE_*` bits | before a waypoint move is launched |
| 6 | `MCM_HOOK_PLAYER_GOSSIP_HELLO` | `McmHookPlayerGossipHello` | `player`, `creature` | notification | a player opens a creature's gossip |
| 7 | `MCM_HOOK_PLAYER_EQUIP_ITEM` | `McmHookPlayerEquipItem` | `player`, `item` | notification | a player equips an item |
| 8 | `MCM_HOOK_PLAYER_RESPEC_COST` | `McmHookPlayerRespecCost` | `player`, `cost` in/out (copper) | return true = the reset is free | the talent reset cost of a player is asked |
| 9 | `MCM_HOOK_PLAYER_REMOVE_TRANSMOGS_TO_ITEM` | `McmHookPlayerRemoveTransmogs` | `player`, `item_id` | notification | `Player::RemoveTransmogsToItem` |
| 10 | `MCM_HOOK_CHAR_CREATE_EXTRA` | `McmHookCharCreateExtra` | `account_id`, `guid_low`, `challenge_mask` | notification (no Player object yet) | after a character was created and saved |
| 11 | `MCM_HOOK_PLAYER_XP_RATE` | `McmHookPlayerXpRate` | `player`, `mode`, `kill_rate`, `elite_rate`, `multiplier`, `share` (since 48) | mode 0 own kill, 1 base XP of a group kill (rates), 2 one member's share outside a dungeon (`multiplier`, `share`); all in/out | before the XP of a creature kill is scaled for a player |
| 12 | `MCM_HOOK_PLAYER_PVP_STATE` | `McmHookPlayerPvpState` | `player`, `state` in/out | module may change the PvP state set | `Unit::SetPvP` on a player |
| 13 | `MCM_HOOK_PLAYER_CAN_EQUIP` | `McmHookPlayerCanEquip` | `player`, `item` (may be null), `proto`, `result` | `result` = an `EQUIP_ERR_*` refuses | a player equips an item and the core found no objection |
| 14 | `MCM_HOOK_PLAYER_HARDCORE_STATUS` | `McmHookPlayerHardcoreStatus` | `player`, `old_status`, `new_status` | **reserved**: no longer fired; id and struct stay | never |
| 15 | `MCM_HOOK_CHAR_DELETE` | `McmHookCharDelete` | `account_id`, `guid_low`, `hardcore_status` (always 0), `final_delete`, `force_final` out | `force_final` = 1 removes the rows for good where the core would only hide the character | `Player::DeleteFromDB` start, before anything is removed |
| 16 | `MCM_HOOK_PLAYER_HONOR_RANK_DISPLAY` | `McmHookPlayerHonorRankDisplay` | `player`, `rank` in/out, `keep` out, `bar` in/out (since 51) | `keep` = 1 writes neither rank byte nor honor bar | `HonorMgr::Update` before `PLAYER_BYTES_3` and the bar are written |
| 17 | `MCM_HOOK_PLAYER_CAN_GROUP_INVITE` | `McmHookPlayerCanGroupInvite` | `player`, `target`, `group`, `stage`, `result` | stage 0 invite, 1 invite into an existing group, 2 accept; `result` = 1 refuses | GroupHandler |
| 18 | `MCM_HOOK_PLAYER_CAN_TRADE` | `McmHookPlayerCanTrade` | `player`, `other`, `result` | `result` = 1 refuses | before a trade opens |
| 19 | `MCM_HOOK_PLAYER_CAN_SEND_MAIL` | `McmHookPlayerCanSendMail` | `player`, `receiver_guid`, `money`, `cod`, `has_item`, `result` | `result` = 1 refuses | a mail with money, COD or an item, before the receiver is looked up |
| 20 | `MCM_HOOK_PLAYER_CAN_USE_AUCTION` | `McmHookPlayerCanUseAuction` | `player`, `auctioneer_guid`, `result` | `result` = 1 refuses | the auctioneer is clicked |
| 21 | `MCM_HOOK_AUCTION_MAIL_SEND` | `McmHookAuctionMailSend` | `character_guid`, `kind` (`McmAuctionMailKind` 0-4), `skip` | `skip` = 1: no mail, its content is lost | before an auction mail to a character |
| 22 | `MCM_HOOK_LFG_MATCH_KEY` | `McmHookLfgMatchKey` | `player`, `key` out | only equal keys are matched (0 without a module) | a player or group leader joins the LFG queue |
| 23 | `MCM_HOOK_UNIT_CAN_TARGET` | `McmHookUnitCanTarget` | `caster`, `caster_player`, `target`, `spell_info`, `stage`, `result` | stage 0 explicit spell target (`SPELL_FAILED_BAD_TARGETS`), 1 friendly area target (left out), 2 attack on a PvP-flagged player (not attackable); `result` = 1 | spell targeting and attack validity between players |
| 24 | `MCM_HOOK_CREATURE_CAN_AGGRO` | `McmHookCreatureCanAggro` | `creature`, `target`, `spell_info` (stage 4), `stage`, `result` | stage 0 proximity aggro, 1 pet may attack, 2 line of sight (PetEventAI), 3 civilian calls guards, 4 charm cast with `CF_IGNORE_HARDCORE_TARGETS`; `result` = 1 refuses | creature AI, guards, creature casts |
| 25 | `MCM_HOOK_PLAYER_ENV_DAMAGE` | `McmHookPlayerEnvDamage` | `player`, `stage`, `type`, `damage` in/out (0, 3), `veto` | stage 0 environmental damage, 1 mirror timer, 2 fall under the map, 3 fall damage; `veto` = 1: no damage / timer inactive / only the graveyard teleport | environmental damage, mirror timers, falls |
| 26 | `MCM_HOOK_PLAYER_GRACE_EVENT` | `McmHookPlayerGraceEvent` | `player`, `stage` | notification: 0 transport teleport, 1 move on a transport, 2 lost socket | moments after which a module may grant a grace |
| 27 | `MCM_HOOK_PLAYER_DISCONNECT_TIMER` | `McmHookPlayerDisconnectTimer` | `player`, `timer_ms` in/out (core 120000) | module sets how long a lost socket keeps the character in the world | WorldSession, lost socket |
| 28 | `MCM_HOOK_GM_COMMAND_TARGET` | `McmHookGmCommandTarget` | `handler`, `target`, `command` (`damage`/`die`/`fear`/`kick`), `args`, `result` | `result` = 1 refuses; the module printed why | GM commands that hurt or remove a player |
| 29 | `MCM_HOOK_PINFO_EXTRA_LINE` | `McmHookPinfoExtraLine` | `handler`, `target_guid`, `account_id`, `online` | module prints its own lines | `.pinfo`, after the guild line |
| 30 | `MCM_HOOK_PLAYER_CHAT_UNKNOWN_TYPE` | `McmHookPlayerChatUnknownType` | `player`, `type`, `lang`, `message`, `handled` | `handled` = 1: no error log. Chat type 0x5E reaches it since 57 | a chat type the core does not handle |
| 31 | `MCM_HOOK_PLAYER_BUILD_REPOP` | `McmHookPlayerBuildRepop` | `player`, `no_corpse` | `no_corpse` = 1: the core clears the death timer, sets DEAD and stops (no corpse) | `Player::BuildPlayerRepop` after the ghost form |
| 32 | `MCM_HOOK_PLAYER_CAN_RESURRECT` | `McmHookPlayerCanResurrect` | `player`, `force`, `result` | `result` = 1: stays dead | `Player::ResurrectPlayer` start |
| 33 | `MCM_HOOK_PLAYER_RELEASE_WINDOW` | `McmHookPlayerReleaseWindow` | `player`, `no_release` | `no_release` = 1: no release button | `Player::KillPlayer` |
| 34 | `MCM_HOOK_PLAYER_CAN_TAKE_QUEST` | `McmHookPlayerCanTakeQuest` | `player`, `quest`, `stage`, `msg`, `result` | stage 0 may take (`result` 1 = cannot), 1 PvP quest accepted (`result` 1 = no PvP flag), 2 details sent (ignored) | quests |
| 35 | `MCM_HOOK_PLAYER_CAN_DUEL` | `McmHookPlayerCanDuel` | `player`, `target`, `result` | `result` = 1 refuses | duel accepted, before it starts |
| 36 | `MCM_HOOK_UNIT_DEAL_DAMAGE` | `McmHookUnitDealDamage` | `attacker`, `victim`, `spell_info`, `stage`, `damage` in/out (stage 0), `veto` (stage 1) | stage 0 before the health check, damage in/out; stage 1 the damage would kill: `veto` = 1 deals no damage (`DealDamage` returns 0) | `Unit::DealDamage` |
| 37 | `MCM_HOOK_UNIT_KILLED` | `McmHookUnitKilled` | `killer`, `victim` (Player), `spell_info` | notification | `Unit::Kill` killed a player, after the kill rewards |
| 38 | `MCM_HOOK_CREATURE_KILL_XP` | `McmHookCreatureKillXp` | `unit`, `creature`, `mode`, `xp` in/out | mode 0 own kill, 1 base XP of a group kill | `MaNGOS::XP::Gain` after the core computed it |
| 39 | `MCM_HOOK_PLAYER_QUEST_XP` | `McmHookPlayerQuestXp` | `player`, `quest`, `rewarded_before`, `base_xp`, `rate`, `give_multiplier` (all in/out) | shown XP = `base_xp * rate`; `give_multiplier` changes only the XP given | `Player::RewardQuest` before the XP is given |
| 40 | `MCM_HOOK_PLAYER_EXPLORE_XP` | `McmHookPlayerExploreXp` | `player`, `area_id`, `area_level`, `xp` in/out | XP given and sent | `Player::CheckAreaExploreAndOutdoor` |
| 41 | `MCM_HOOK_PLAYER_REST` | `McmHookPlayerRest` | `player`, `stage`, `seconds`, `offline`, `in_rest_place`, `xp`, `value` in/out, `cap` in/out | stage 0 pool growth, 1 new pool value and cap, 2 rested bonus of a kill | the rested XP pool |
| 42 | `MCM_HOOK_CREATURE_KILL_TAP` | `McmHookCreatureKillTap` | `creature`, `allowed` in/out | `allowed` = 1: the tapper gets loot, XP and reputation although others did most damage | `Unit::Kill` of a creature |
| 43 | `MCM_HOOK_INSTANCE_RESET_PLAYERS` | `McmHookInstanceResetPlayers` | `map`, `map_id`, `instance_id`, `method` (1-4), `is_raid`, `invalidate` in/out | `invalidate` = 1: every player inside loses instance validity (no kill XP, homebind countdown) | `DungeonMap::Reset` with players inside (not "reset all") |
| 44 | `MCM_HOOK_PLAYER_HOMEBIND_EXPIRE` | `McmHookPlayerHomebindExpire` | `player`, `death_state` | notification; module may change the player (revive) before the teleport | `Player::UpdateHomebindTime`, countdown ended |
| 45 | `MCM_HOOK_HONOR_ADD` | `McmHookHonorAdd` | `player`, `source`, `type`, `week_begin_day`, `cp`, `old_rank_points`, `rank_points`, `record_cp`, `credit`, `creature_credit_rank`, `skip` | in/out rank points, record, credit (0 = no `SMSG_PVP_CREDIT`), credit rank; `skip` = 1: nothing recorded (`Add` returns false) | `HonorMgr::Add` |
| 46 | `MCM_HOOK_HONOR_RANK` | `McmHookHonorRank` | `stage`, `rank_points`, `total_hk`, `rank`, `visual_rank`, `min_rp`, `max_rp`, `positive` | stage 0 rank of rank points (`CalculateRank`), 1 bounds of a rank (`CalculateRankInfo`); all in/out | honor rank table |
| 47 | `MCM_HOOK_HONOR_MAINTENANCE` | `McmHookHonorMaintenance` | `stage`, `no_standing`, `guid`, `level`, `hk`, `dk`, `cp`, `old_rp`, `highest_rank`, `earning`, `new_rp`, `standing` | stage 0 weekly period begins (`no_standing` = 1: no pool), stage 1 per character (`new_rp`, `standing` in/out) | `HonorMaintenancer::DoMaintenance` |
| 48 | `MCM_HOOK_GM_MODIFY_HONOR` | `McmHookGmModifyHonor` | `handler`, `target`, `field`, `amount`, `handled` | `handled` = 1: module did it and printed the answer | `.modify honor` with an unknown field, or `rank` >= `HONOR_RANK_COUNT` (since 56) |
| 49 | `MCM_HOOK_HONOR_KILL_GAIN` | `McmHookHonorKillGain` | `kind`, `killer`, `victim`, `battleground`, `killer_level`, `victim_level`, `victim_rank`, `total_kills`, `group_size`, `gain` in/out | kind 0 `HonorableKillPoints`, 1 one bonus unit (`GetBonusHonorFromKill`) | kill honor formula |
| 50 | `MCM_HOOK_HONOR_KILL_REWARD` | `McmHookHonorKillReward` | `stage`, `victim`, `rewarded`, `share`, `points` in/out, `skip` | stage 0 `skip` = 1: nobody gets honor; stage 1 per rewarded player (`points` <= 0 = none) | `Player::RewardHonorOnDeath` after the honorless check |
| 51 | `MCM_HOOK_BG_BONUS_HONOR` | `McmHookBgBonusHonor` | `battleground`, `bg_type_id`, `bracket`, `reason` (`McmBgHonorReason` 0-16), `weekend`, `team`, `honor` in/out | `honor` 0 = none | `BattleGround::RewardBonusHonorToTeam` (WS, AB, AV bonus honor) |
| 52 | `MCM_HOOK_HONOR_PERIOD_END` | `McmHookHonorPeriodEnd` | `stage`, `city_protector`, `skip` | stage 0 (only with `PvP.CityProtector`) `skip` = 1: no city titles; stage 1 after the period is written | `HonorMaintenancer::DoMaintenance` |
| 53 | `MCM_HOOK_HONOR_UPDATE` | `McmHookHonorUpdate` | `player`, `rank_points` in/out | rank and honor fields computed from the result | start of `HonorMgr::Update` |
| 54 | `MCM_HOOK_BG_REPUTATION` | `McmHookBgReputation` | `battleground`, `bg_type_id`, `weekend`, `faction_id`, `team`, `reputation` in/out | 0 = none | `BattleGround::RewardReputationToTeam` |
| 55 | `MCM_HOOK_PVP_KILL_REWARD` | `McmHookPvpKillReward` | `killer`, `victim`, `victim_is_player` | notification | `Player::RewardSinglePlayerAtKill` of a player or a unit a player charms or owns |
| 56 | `MCM_HOOK_PLAYER_KILLED` | `McmHookPlayerKilled` | `player`, `just_died` | notification; `just_died` 0 = corpse state set again (relog) | end of `Player::KillPlayer` |
| 57 | `MCM_HOOK_PLAYER_SAVE` | `McmHookPlayerSave` | `player` | notification inside the save transaction; a statement sent now joins it (the row is a REPLACE) | `Player::SaveToDB`, after the `characters` row |
| 58 | `MCM_HOOK_CHAR_ENUM_FLAGS` | `McmHookCharEnumFlags` | `guid_low`, `flags` in/out | `CHARACTER_FLAG_*` bits to send | character list, per entry |
| 59 | `MCM_HOOK_UNIT_ATTACK_OUTCOME` | `McmHookUnitAttackOutcome` | `unit`, `target`, `proc_extra`, `is_victim`, `att_type`, `spell_id` | notification | `Unit::ProcSkillsAndReactives`: crit, parry, dodge or block, after the core's reactive states |
| 60 | `MCM_HOOK_BG_PREMATURE_WINNER` | `McmHookBgPrematureWinner` | `battleground`, `bg_type_id`, `winner` in/out | `winner` = a `Team`, 0 = none | `BattleGround::Update`, premature finish timer ran out |
| 61 | `MCM_HOOK_LAB_ENCOUNTER` | `McmHookLabEncounter` | `map`, `gm`, `type` (instance data slot), `phase`, `offered` out | phase 0 = is the encounter offered (`offered` = 1 when the instance data lets the lab mark the slot DONE), phase 1 = the slot was set DONE, run what the real fight leaves behind | module to module: `.lab instance done <slot>` of `mod-lab` asks every `WorldScript`; the core never fires it |
| 62 | `MCM_HOOK_BOT_REPOP_ENTRANCE` | `McmHookBotRepopEntrance` | `player` (`Player*`), `map_id`, `x`, `y`, `z`, `managed` in/out, `trigger_id` in/out | `managed` = 1: the player is a module-managed bot, the core revives it at full health just inside the dungeon's entrance (`ObjectMgr::GetMapEntranceTrigger`) instead of at the outdoor graveyard; `trigger_id` = the area trigger of another door (0 = the default entrance), taken only when it is a registered area trigger outside the map that teleports into it with valid coordinates; level and condition of the door are not checked. Both fields are 0 on entry; with `managed` left at 0 the core's normal release applies | `Player::RepopAtGraveyard` for a dead player in a map that `IsDungeon()`, only when a module called `McmWantHook(62)`; `x, y, z` = the corpse if it is in this map, else the player |

Pointer fields are `void*` / `void const*` of the type named in the header comment (`Player*`, `Unit*`, `Creature const*`, `SpellEntry const*`, ...). `McmHookCall.h` gives two typed helpers to the core: `McmAuctionMailSkipped` (21) and `McmLfgMatchKey` (22).

## D.4 Appended script virtuals (minors 59, 60, 72, 73)
Three virtuals were appended, with empty defaults, to classes a module derives from: `AuraScript::OnCharmStateChanged(aura, caster, target, apply)` (59), `SpellScript::OnSuccessfulSpecificDispel(spell, effIdx, removedAura, removedAuraCasterGuid, dispelCount)` (59), `SpellScript::OnSummonBeforeAdd(spell, summon, summonIndex)` (60). A module built before that minor MUST be rebuilt before it derives from these classes. This is an exception to D.1 (see `DIVERGENCES.md` and G, decision M2).

Two more came before the freeze tag as baseline corrections (all modules were rebuilt with the core): `CreatureAI::OnAddToWorld()` and `CreatureAI::CanCastSpell(target, spell, isTriggered, canIgnoreLOS)` (72; `Unit::AddToWorld` calls the first) and `ZoneScript::OnCreatureKilled(creature, killer)` (73; its default calls `OnCreatureDeath`). Since the tag `mcm-api-1.0` (API 1.73) no virtual has been appended: minors 74-79 add exports, a capability, one hook id (62, minor 78) and core behaviour only. Minor 79 makes the core call two virtuals of `PlayerScript` that already exist (`IsManagedBot`, `GetBotRoles`, 1.67); it appends none.

## D.5 Capabilities (`src/game/Mcm/McmCapabilities.inc`)
A module lists what it needs in `required_caps` (gate row 13). The reference core offers 16: `hook.abi-line`, `hook.mcm-reserved-block`, `hook.script-command-override`, `hook.world-started`, `hook.spell-hit-unit`, `hook.player-explore-area`, `hook.object-scale`, `hook.waypoint-move-options`, `hook.player-gossip-hello`, `hook.player-equip-item`, `ext.visibility-distance`, `ext.visibility-filter`, `ext.spell-target-filter`, `ext.spell-damage`, `ext.visible-item-entry`, `ext.module-swap` (since 1.74). Hooks 11-62 have no capability name: a module that needs one sets `api_minor_required` to the minor that added it. Removing a capability is a major change.

## D.6 Registries and extension points (`src/game/Mcm/McmExtensions.h`)
All registrations happen at start-up (single thread). The first registration of an id stands; a second is refused. Everything is sealed after `MCM_HOOK_WORLD_STARTED` (A.4); later calls are refused with a log line. Lookups after the seal are read-only.

| registry | function | rule |
|---|---|---|
| script commands | `McmRegisterScriptCommand(id, run[, check])` | ids >= `MCM_SCRIPT_COMMAND_BASE` (1000) |
| command override | `McmOverrideScriptCommand(id, run[, check])` | id < `SCRIPT_COMMAND_MAX` replaces the core handler; `SCRIPT_COMMAND_MAX` <= id < 1000 is claimed like a 1000+ id. Capability `hook.script-command-override` |
| conditions | `McmRegisterCondition(type, targetRequirement, meets[, valid])` | types >= `MCM_CONDITION_BASE` (1000) |
| row translators | `McmRegisterScriptRowTranslator`, `McmRegisterConditionRowTranslator` | one per kind; rewrites a row of another numbering onto core or MCM ids before validation |
| target types | `McmRegisterTargetType`, `McmRegisterTargetTypeStep` | ids >= `MCM_TARGET_TYPE_BASE` (128) |
| script flags | `McmRegisterScriptFlags(mask)` | bits beyond the core's flags that rows may carry |
| loaders | `McmRegisterScriptLoader(fn)` | run after the core's script tables |
| early loading | `McmSetEarlyModuleLoader` (host) | runs `McmRegisterExtensions` of each module (A.4) |
| area triggers | `McmRegisterAreaTriggerHook(fn)` | several; each runs before the core's own trigger script |
| chat channels | `McmRegisterChannelLookup(byId, byName)` | asked before `ChatChannels.dbc` |
| visibility | `McmRegisterVisibilityDistance`, `McmRegisterVisibilityFilter` | one each |
| spell rows | `McmRegisterSpellTargetFilter`, `McmRegisterSpellDamage` | asked only where no spell script is bound |
| visible item | `McmRegisterVisibleItemEntry` | one |
| skill/race/class | `McmRegisterSkillRaceClassLookup` | asked before the dbc |
| WorldSafeLocs | `McmAddWorldSafeLocAlias(alias, target)` (53), `McmAddWorldSafeLocMapAlias(id, map, target)` (55) | start-up only, before the battleground templates load |
| world hooks | `McmRegisterWorldHooks(McmWorldHooks)` | one module; map enter/leave, map update, aura events, dispel, instance data for a map without script, point arrival |
| content phases | `McmRegisterPatchName(id, name)` | ids 11..255; 0..10 are the core's; stable once used |
| hook subscription | `McmWantHook(id)` | guarded hooks (D.2) |
| battleground types | `BattleGroundMgr::RegisterBattleGroundType(type, map, queue, weekend holiday)` | type and queue ids 4..7; before the templates load |

`MCM_MAP_EXTRA_MEMBERS_FILE`: a module build may define it as a file of member function declarations included into `class Map` (no data member, no virtual; layout proven unchanged by `tools/mcm/map_hook_layout_check.py`).

## D.7 Module data (`src/game/Mcm/McmStore.h`)
Per-object and per-map data under a string key unique to the module (`"<module>.<what>"`): `McmObjectDataFind/Put/Erase`, `McmMapDataFind/Put/Erase`, templates `McmObjectData<T>(obj, key)` and `McmMapData<T>(map, key)`. The core destroys the data through the module's destroy callback in `~WorldObject` and `~Map`. Access only from the thread that owns the object's map (documented, not enforced; the store is not locked). A module that keeps mutable global state must not assume one map thread.

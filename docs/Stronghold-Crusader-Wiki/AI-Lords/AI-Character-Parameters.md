# AI Character Parameters (AIC)

The personality of each AI lord in Stronghold Crusader is defined by a set of 169 parameters. These control everything from their economy and castle building to their military strategy.

> [!IMPORTANT]
> In UCP3, AIC Loader can load personality files, and AI Swapper can load the lowercase `aic` object in `character.json`. The vanilla parameters below retain their meaning. See [Fields added by modules](#fields-added-by-modules) for the extra AIV Troop Behaviour, AI: Ox Tethers, and AIC Tactics fields, their provider modules, required versions and activation settings.

| Name | Value Type | Description |
| :--- | :--- | :--- |
| **Economy & Popularity** | | |
| `CriticalPopularity` | 0-10000 | 10000 = 100 popularity. Below this, the AI sells goods aggressively to raise gold. |
| `LowestPopularity` | 0-10000 | Below this, AI sets taxes towards `TaxesMin` and gives extra rations until `HighestPopularity` is reached. |
| `HighestPopularity` | 0-10000 | Above this, AI increases taxes until a stable popularity modifier of 0 to -3 is achieved. |
| `TaxesMin` | 0-12 | Minimum tax level allowed. Maps to the in-game tax settings from +7 to -24 popularity. |
| `TaxesMax` | 0-12 | Maximum tax level allowed. |
| **Resource Management** | | |
| `Farm1` - `Farm8` | FarmBuilding | An array of 8 farm building slots. The AI builds these in sequence. |
| `PopulationPerFarm` | Integer | The AI builds one farm for every X peasants. Set to 0 to disable. |
| `PopulationPerWoodcutter`| Integer | Builds one woodcutter for every X peasants. |
| `PopulationPerQuarry` | Integer | Builds one stone quarry for every X peasants. |
| `PopulationPerIronmine` | Integer | Builds one iron mine for every X peasants. |
| `PopulationPerPitchrig` | Integer | Builds one pitch rig for every X peasants. |
| `MaxFarms` | Integer | Maximum number of farms the AI will build. |
| `MaxWoodcutters` | Integer | Maximum number of woodcutters. |
| `MaxQuarries` | Integer | Maximum number of quarries. |
| `MaxIronmines` | Integer | Maximum number of iron mines. |
| `MaxPitchrigs` | Integer | Maximum number of pitch rigs. |
| `BuildInterval` | Ticks | Game ticks between construction attempts. Only applies when gold is <= 5000. |
| `ResourceRebuildDelay`| Ticks | Delay before the AI rebuilds a destroyed resource building. |
| `MaxFood` | Integer | Max stock for each individual food type (apples, cheese, etc.). |
| `MinimumApples` | Integer | Emergency reserve. AI will buy apples if stock falls below this. |
| `MinimumCheese` | Integer | Emergency reserve for cheese. |
| `MinimumBread` | Integer | Emergency reserve for bread. |
| `MinimumWheat` | Integer | AI will prioritize buying wheat if stock falls below this. |
| `MinimumHop` | Integer | AI will prioritize buying hops if stock falls below this. |
| `TradeAmountFood` | Integer | The quantity of food/wheat/hops bought in a single transaction. |
| `TradeAmountEquipment`| Integer | The quantity of weapons/armor bought in a single transaction. |
| `DoubleRationsFoodThreshold` | Integer | The AI gives double rations if its stock of a food type exceeds this value. |
| `MaxWood` | Integer | Maximum wood to store in the stockpile. |
| `MaxStone` | Integer | Maximum stone to store in the stockpile. |
| `MaxResourceOther` | Integer | Maximum stock for hops, iron, pitch, and flour. |
| `MaxEquipment` | Integer | Maximum stock for each individual weapon/armor type. |
| `MaxBeer` | Integer | Maximum beer to store in the stockpile. |
| `MaxResourceVariance` | Integer | Tolerance for all goods before the AI sells excess back down to its max stock level. |
| `SellResource01`-`15` | Resource | An array defining which resources the AI sells immediately upon acquiring them. |
| **Military & Recruitment** | | |
| `RecruitGoldThreshold`| Gold | AI will not recruit attack/defense units (except sorties) or buy workshop resources if its gold is below this value. |
| `RecruitProbDefDefault`| Percent | Probability (0-100) of recruiting a defensive unit when in a 'default' power state. |
| `RecruitProbDefWeak` | Percent | Probability of recruiting a defensive unit when in a 'weak' power state. |
| `RecruitProbDefStrong` | Percent | Probability of recruiting a defensive unit when in a 'strong' power state. |
| `RecruitProbRaidDefault`| Percent | Probability of recruiting a raid unit (Default, Weak, Strong probabilities should sum to 100). |
| `RecruitProbRaidWeak` | Percent | Probability of recruiting a raid unit when weak. |
| `RecruitProbRaidStrong` | Percent | Probability of recruiting a raid unit when strong. |
| `RecruitProbAttackDefault` | Percent | Probability of recruiting an attack unit. |
| `RecruitProbAttackWeak` | Percent | Probability of recruiting an attack unit when weak. |
| `RecruitProbAttackStrong`| Percent | Probability of recruiting an attack unit when strong. |
| `RecruitInterval` | Ticks | Base interval between recruitment attempts. |
| `RecruitIntervalWeak`| Ticks | Recruitment interval when the AI is weak (e.g., <8 troops, <200 gold). |
| `RecruitIntervalStrong`| Ticks | Recruitment interval when the AI is strong (e.g., >=40 troops, >=200 gold). |
| **Defense** | | |
| `DefTotal` | Integer | Total number of defensive units (wall + patrol) the AI aims to maintain. |
| `DefUnit1` - `DefUnit8` | Unit | An array of 8 defensive unit slots. The AI recruits from this list in order. |
| `DefDiggingUnit` | DiggingUnit | Unit type used to dig the AI's own moat. |
| `DefDiggingUnitMax`| Integer | Maximum number of moat diggers. |
| `DefWallPatrolGroups` | Integer | Number of defensive wall-patrol groups used by native and custom patrol movement. |
| `DefWallPatrolRallyTime` | Ticks | Time for patrol groups to move between AIV-defined rally points. |
| `DefSiegeEngineGoldThreshold` | Gold | Gold threshold for building defensive siege engines. |
| `DefSiegeEngineBuildDelay` | Ticks | Delay before building/rebuilding AIV-defined defensive siege engines. |
| **Sorties (Reaction Force)** | | |
| `SortieUnitRanged` | Unit | Ranged unit sent to guard recently attacked buildings. |
| `SortieUnitRangedMin`| Integer | Minimum number required before sending them out. |
| `SortieUnitMelee` | Unit | Melee unit sent to attack enemies attacking the AI's buildings/workers. |
| `SortieUnitMeleeMin` | Integer | Minimum number required before sending them out. |
| **Raids (Harassment)** | | |
| `RaidUnitsBase` | Integer | Base number of units in a raid force. |
| `RaidUnitsRandom` | Integer | Maximum random number of additional units for a raid. |
| `RaidUnit1` - `RaidUnit8` | Unit | An array of 8 raid unit slots. |
| `RaidRetargetDelay` | Ticks | Time until raiding units are given a new command. |
| `HarassingSiegeEngine1`-`8` | SiegeEngine | Array of harassing siege engines the AI can build. |
| `HarassingSiegeEnginesMax` | Integer | Maximum number of harassing siege engines (capped at 10). |
| **Attacks (Main Sieges)** | | |
| `TargetChoice` | TargetingType | Defines how the AI chooses its main attack target (Gold, Balanced, Closest, etc.). |
| `AttForceBase` | Integer | The base number of units in a main attack force. |
| `AttForceRandom` | Integer | Maximum random number of additional units in an attack. |
| `AttForceSupportAllyThreshold` | Integer | If the attack force exceeds this size, the AI will assist allies. |
| `AttForceRallyPercentage`| Percent | Percentage of the attack force that must gather before launching the assault (0-100). |
| `AttAssaultDelay`| Ticks | Delay before the main army attacks after siege engines are in position. |
| `AttMaxEngineers` | Integer | Maximum number of engineers in an attack force. |
| `AttMaxLaddermen` | Integer | Maximum number of laddermen. |
| `AttMaxTunnelers`| Integer | Maximum number of tunnelers. |
| `AttMaxAssassins` | Integer | Maximum number of assassins. |
| `AttUnitMain1`-`4`| Unit | The four primary unit types for the main attack army. Recruited in order of cost/priority. |
| `AttMaxDefault` | Integer | The number of main army units to recruit before filling out other specialist roles (laddermen, assassins, etc.). |
| `SiegeEngine1`-`8`| SiegeEngine | Array of siege engines for the main attack. |
| `CowThrowInterval` | Integer | Number of stones thrown by catapults/trebs before launching a diseased cow. 0 disables, -1 is cows only. |

## Fields added by modules

These fields are registered by the named module through [AIC Loader](https://github.com/UnofficialCrusaderPatch/extension-aicloader). Installing a UCP framework version alone does not add them. Enable the provider module and its AIC mode, and declare the provider in your AI extension's `definition.yml` dependencies when your AI relies on these rules. A field supplied without its provider is unknown to the loader.

The fields belong to an **AI personality**, not a player slot. Players using the same personality share the settings. Supply them either in `Personality` in an AIC Loader file, or in the lowercase `aic` object in AI Swapper's `character.json`. AI Swapper is needed only for the latter route, not for these extra fields themselves. Field names and string values are case-sensitive.

### AIV Troop Behaviour

**Introduced by:** `aiv-troops-behaviour` 0.2.0 ([feature PR](https://github.com/DanielFleger/ucp3-fixes/pull/2)). These are the named-value fields in the proposed module; the feature is not yet a stable store release. The former narrow `aiv-troop-spot-fix` does not provide them.

**Requirements:** Crusader or Crusader Extreme 1.41, framework >=3.0.4, frontend >=1.0.16, and `aicloader >=1.1.0`. Enable the module, then **Troop settings** and **Use AIC overrides** under **AI → AIV Troop Behaviour**. The position-loading fix alone does not enable the extra behavior fields. AI Swapper is optional.

The two settings are independent:

- **InitialRole:** `"defend"` assigns unassigned starting/scenario troops to defense; `"dig"` assigns capable troops to moat digging. This does not replace normal recruitment settings or reassign units already in a group.
- **Movement:** `"hold"` keeps a defensive group at its assigned AIV slot; `"patrol"` cycles between slots using `DefWallPatrolGroups` and `DefWallPatrolRallyTime`. Holding does not disable combat or special duties. Zero patrol groups means no cycling; absent AIV slots produce no custom slot order.

Omit a field to inherit the next applicable setting. Priority is **troop AIC → common AIC → troop menu choice → game behavior**, including enabled fixes. There are no public numeric values or explicit native/inherit values. No overrides and untouched menu settings preserve game behavior.

The common role accepts only `"defend"`. Select `"dig"` explicitly for Engineers, Crusader archers, Spearmen, Pikemen, Macemen or Slaves. Other troops cannot dig. If a capable unit's live digging flag is disabled, a digging request falls back to defense; digging also needs moat tiles.

| Field | Allowed values | Applies to |
| --- | --- | --- |
| `AIVTroops_InitialRole` | `"defend"` | Common starting/scenario role |
| `AIVTroops_Movement` | `"hold"`, `"patrol"` | Common defender movement |
| `AIVTroops_InitialRole_Engineer` | `"defend"`, `"dig"` | Engineers: starting/scenario role |
| `AIVTroops_Movement_Engineer` | `"hold"`, `"patrol"` | Engineers: defender movement |
| `AIVTroops_InitialRole_Archer` | `"defend"`, `"dig"` | Crusader archers: starting/scenario role |
| `AIVTroops_Movement_Archer` | `"hold"`, `"patrol"` | Crusader archers: defender movement |
| `AIVTroops_InitialRole_Crossbowman` | `"defend"` | Crossbowmen: starting/scenario role |
| `AIVTroops_Movement_Crossbowman` | `"hold"`, `"patrol"` | Crossbowmen: defender movement |
| `AIVTroops_InitialRole_Spearman` | `"defend"`, `"dig"` | Spearmen: starting/scenario role |
| `AIVTroops_Movement_Spearman` | `"hold"`, `"patrol"` | Spearmen: defender movement |
| `AIVTroops_InitialRole_Pikeman` | `"defend"`, `"dig"` | Pikemen: starting/scenario role |
| `AIVTroops_Movement_Pikeman` | `"hold"`, `"patrol"` | Pikemen: defender movement |
| `AIVTroops_InitialRole_Maceman` | `"defend"`, `"dig"` | Macemen: starting/scenario role |
| `AIVTroops_Movement_Maceman` | `"hold"`, `"patrol"` | Macemen: defender movement |
| `AIVTroops_InitialRole_Swordsman` | `"defend"` | Swordsmen: starting/scenario role |
| `AIVTroops_Movement_Swordsman` | `"hold"`, `"patrol"` | Swordsmen: defender movement |
| `AIVTroops_InitialRole_Knight` | `"defend"` | Knights: starting/scenario role |
| `AIVTroops_Movement_Knight` | `"hold"`, `"patrol"` | Knights: defender movement |
| `AIVTroops_InitialRole_Slave` | `"defend"`, `"dig"` | Slaves: starting/scenario role |
| `AIVTroops_Movement_Slave` | `"hold"`, `"patrol"` | Slaves: defender movement |
| `AIVTroops_InitialRole_Slinger` | `"defend"` | Slingers: starting/scenario role |
| `AIVTroops_Movement_Slinger` | `"hold"`, `"patrol"` | Slingers: defender movement |
| `AIVTroops_InitialRole_Assassin` | `"defend"` | Assassins: starting/scenario role |
| `AIVTroops_Movement_Assassin` | `"hold"`, `"patrol"` | Assassins: defender movement |
| `AIVTroops_InitialRole_ArabianArcher` | `"defend"` | Arabian archers: starting/scenario role |
| `AIVTroops_Movement_ArabianArcher` | `"hold"`, `"patrol"` | Arabian archers: defender movement |
| `AIVTroops_InitialRole_HorseArcher` | `"defend"` | Horse archers: starting/scenario role |
| `AIVTroops_Movement_HorseArcher` | `"hold"`, `"patrol"` | Horse archers: defender movement |
| `AIVTroops_InitialRole_ArabianSwordsman` | `"defend"` | Arabian swordsmen: starting/scenario role |
| `AIVTroops_Movement_ArabianSwordsman` | `"hold"`, `"patrol"` | Arabian swordsmen: defender movement |
| `AIVTroops_InitialRole_FireThrower` | `"defend"` | Fire throwers: starting/scenario role |
| `AIVTroops_Movement_FireThrower` | `"hold"`, `"patrol"` | Fire throwers: defender movement |

Example AIC Loader file, referenced through `aicloader.aicFiles`:

```json
{
  "AICharacters": [
    {
      "Name": "Rat",
      "Personality": {
        "AIVTroops_InitialRole": "defend",
        "AIVTroops_InitialRole_Slave": "dig",
        "AIVTroops_Movement": "hold",
        "AIVTroops_Movement_Spearman": "patrol",
        "DefWallPatrolGroups": 2,
        "DefWallPatrolRallyTime": 10
      }
    }
  ]
}
```

For AI Swapper, put the same fields in `character.json`'s `aic` object:

```json
{
  "aic": {
    "AIVTroops_InitialRole_Slave": "dig",
    "AIVTroops_Movement_Spearman": "patrol"
  }
}
```

Restart and start a new match after editing. AIC reset clears this module's overrides and returns to the menu defaults. Merely omitting a field from a later partial AIC write does not clear a value already applied in that session. Earlier unreleased builds accepted numbers: replace role 1/2 with `"defend"`/`"dig"`, movement 1/2 with `"hold"`/`"patrol"`, and remove -1/0 fields. Removing an old explicit 0 now inherits other configured choices.

### AI: Ox Tethers

**Introduced by:** [`ai-ox-tethers` 1.0.0](https://github.com/gynt/ucp-extension-ai-ox-tethers/tree/26c92fa). These seven fields remain numeric in 1.0.3 and the proposed 1.0.4 menu update; the AIV string enums do not apply to them.

**Requirements:** `ai-ox-tethers >=1.0.0`, framework >=3.0.4, frontend >=1.0.2 and `aicloader >=1.1.0`. Enable the module's **Ox Tethers** switch under **AI → Buildings → Ox Tethers**, then select its AIC mode (`oxtethers.mode: use_aic`). The other mode (`override_aic`) uses menu settings and does not register these fields. AI Swapper is optional. Disable the overlapping initial-ox-tether patch in `ucp2-legacy` if it causes a hook conflict.

These fields change whether an AI builds more tethers and which quarry it builds them for. A *linked tether* is associated with the quarry its worker last collected stone from. The five dynamic limits/thresholds apply when `AIOxTethers_Logic` is 1; the initial-tether switch is independent.

| Field | Values | Meaning |
| --- | --- | --- |
| `AIOxTethers_DisableInitialOxTether` | 0 or 1 | 0 keeps the automatic tether when a quarry is built/rebuilt; 1 disables it. |
| `AIOxTethers_Logic` | 0 or 1 | 0 uses the game's additional-tether decision; 1 uses the module's dynamic rules below. |
| `AIOxTethers_MaxOxTethers` | Non-negative integer | Stop requesting additional tethers when the player's total reaches this limit. |
| `AIOxTethers_DynamicMaxOxTethers` | Non-negative number | Stop requesting additional tethers when the total reaches this multiplier × quarry count. |
| `AIOxTethers_MinimumOxTethersPerQuarry` | Non-negative integer | Request a tether for a quarry below this linked-tether count, subject to the two total limits. |
| `AIOxTethers_MaximumOxTethersPerQuarry` | Non-negative integer | Exclude a quarry from stone-load requests when its linked count is at or above this value. Keep the minimum at or below this maximum. |
| `AIOxTethers_ThresholdStoneLoad` | Non-negative number | Request another tether when stored stone / linked tethers exceeds this value. With no linked tether, use stored stone directly. A full stone pile is 48. |

These limits govern new requests; they do not delete existing tethers or cap the game's separate automatic initial-tether placement. Use the initial-tether switch too if that automatic placement should stop. The current AIC handler checks numeric type only, so use the meaningful ranges shown above; it does not enforce the Customizations slider limits.

On initial enable, the menu seeds each AI's values and supplied AIC fields replace them. An AIC reset (including character replacement) instead restores fixed module defaults: initial tether **0**, logic **0**, total **100**, quarry multiplier **3**, minimum **1**, maximum **3**, threshold **20**. Omitted fields after reset retain those reset defaults, which can differ from your menu choices. Explicitly provide the fields your AI depends on.

Example personality fragment (inside `Personality` or `aic` as described above):

```json
{
  "AIOxTethers_DisableInitialOxTether": 1,
  "AIOxTethers_Logic": 1,
  "AIOxTethers_MaxOxTethers": 100,
  "AIOxTethers_DynamicMaxOxTethers": 4,
  "AIOxTethers_MinimumOxTethersPerQuarry": 1,
  "AIOxTethers_MaximumOxTethersPerQuarry": 6,
  "AIOxTethers_ThresholdStoneLoad": 20
}
```

### AIC Tactics

**Introduced by:** [`aic-tactics` 0.0.33](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics).

**Requirements:** Crusader or Crusader Extreme 1.41, `aicloader >=1.1.10`, `ucp2-legacy >=2.15.1`, `map-extensions >=1.2.2`, `protocol >=1.1.10`, and `chat >=1.0.0`. AI Swapper is optional.

When omitted, recruitment, raid, attack, and hidden module fields use their defaults; the launcher-visible options (`AICTactics_SiegeTowerCrew`, `AICTactics_SiegeScreen`, `AICTactics_PatrolMode`, `AICTactics_LordHuntRetarget`, `AICTactics_LordHuntShare`, `AICTactics_BuildingParts`, `AICTactics_AllyRelief`, `AICTactics_AllyGoods`) follow the launcher setting in Customizations. An explicit value overrides the setting for that personality only.

#### Attack stages and the two targets

Every AI attack has two targets: **the walls** (until the breach) and **the lord**.

1. **Rally:** The AI picks an opponent and gathers attack groups near home until `AttForceRallyPercentage` is ready. Lord hunt does not run here.
2. **March and siege camp:** Patrols (`AICTactics_Patrol*`) circle outside the target's walls, siege defence (`AICTactics_SiegeScreen*`) escorts siege engines and boards wall-bound siege towers (`AICTactics_SiegeTowerCrew`), and lord hunt (`AICTactics_LordHuntShare`) can engage if a human lord is off his keep and reachable.
3. **Wall assault:** Extra siege defence groups rejoin before the assault starts. Troops attack walls, towers, gatehouses, and buildings (`AICTactics_BuildingParts`). Against a human player with lord hunt on (`AICTactics_LordHuntRetarget: true` or `AICTactics_LordHuntShare > 0`), the breach counts only once an attack troop can walk or climb to the lord (or he stands on a keep); until then, the walls stay under assault and the first attack group hits the wall, tower, or gatehouse he stands on.
4. **Breach:** Once an attacker can reach the lord, extra patrol groups rejoin and breach orders rush the lord; with a building share, every attack group but the backup goes. With `AICTactics_LordHuntBreachBuildings: true` and a building share, the main army, siege defence, vanguard, and assassins keep splitting off the building share after the breach.

#### Fields

Grouped in the same topics, order, field names, and choices as the AI Toolkit.

| Field (Toolkit name) | Choices / values | Effect |
| --- | --- | --- |
| **Recruitment** | | |
| `RecruitPolicy` — *Recruitment policy* | `"Native"` (Native), `"WeightedRoles"` (Weighted roles) | Recruits either by the game's recruiter or by four shares: defence, raid, attack, and sortie. Any sortie share above `0` switches to `WeightedRoles` automatically. |
| `RecruitProbSortieDefault` — *Sortie share, default strength (%)* | `0`–`100` (`0`) | Sortie share at normal strength. With the defence, raid, and attack shares, must total `100`. |
| `RecruitProbSortieWeak` — *Sortie share, weak (%)* | `0`–`100` (`0`) | Sortie share when weak. The four weak shares must total `100`. |
| `RecruitProbSortieStrong` — *Sortie share, strong (%)* | `0`–`100` (`0`) | Sortie share when strong. The four strong shares must total `100`. |
| `RecruitConditions` — *Conditional recruitment weights* | 0–8 rows `{ When, Defense, Raid, Attack, Sortie }` (`[]`) | Overrides base shares for special situations (first matching row wins). `When` accepts `Strength` (`"Default"`, `"Weak"`, `"Strong"`) and booleans `HomeUnderThreat`, `AttackActive`, `DefenseIncomplete`, `EquipmentSurplus`. Each row totals `100`. |
| `DefRecruitComposition` — *Defensive recruitment composition* | `"Native"` (Native), `"PreserveSlots"` (Preserve defender slots) | `PreserveSlots` keeps the unit mix of `DefUnit1`–`DefUnit8` when hiring defenders. |
| `RecruitInitialDefenseMonths` — *Initial defence (months)* | `0`–`30` or `"Native"` (`"Native"`) | Months at match start to fill defence before raids and attacks. `0` removes the wait; `"Native"` uses the game's 6-month timer (or UCP2-Legacy's setting). |
| **Raids** | | |
| `RaidTargetPolicy` — *Raid targeting rule* | `"Native"` (Native), `"NearestReachable"` (Nearest reachable), `"Opportunistic"` (Opportunistic), `"RandomNearby"` (Random nearby) | How raiders choose target buildings. `Native` keeps game raids and ignores the other raid fields; `Opportunistic` picks weakly defended targets by priority and risk; `RandomNearby` picks a random reachable building and clears nearby ones. |
| `RaidGroupCount` — *Raid groups* | `1`–`4` (`1`) | Splits existing raid troops into up to 4 groups without recruiting extra troops. |
| `RaidMinGroupSize` — *Minimum raid group size* | `1`–`256` (`4`) | Fewest raiders a group needs before leaving. |
| `RaidFocus` — *Raid target priorities* | `"Any"`, `"Food"`, `"Industry"`, `"HighValue"`, or `{ Food?, Industry?, HighValue? }` (`"Any"`) | Preferred building category or percentage weights (total at most `100`; remainder hits any building), for `Opportunistic` and `RandomNearby`. |
| `RaidRiskTolerance` — *Raid risk tolerance* | `"Low"`, `"Medium"`, `"High"` (`"Medium"`) | How much nearby enemy defence raiders accept around a target building. |
| `RaidEnemyScope` — *Enemies eligible for raids* | `"PrimeTarget"` (Primary target), `"AnyEnemy"` (Any enemy) | Raids either the main army's opponent or any enemy, without changing the main army's target. |
| **Attacks and targets** | | |
| `AttackPreparation` — *Attack preparation* | `"Native"` (Native), `"DuringAttack"` (During attack) | `DuringAttack` prepares one next wave at home while the army attacks, and keeps the target for that attack. |
| `AttackTargetPolicy` — *Attack targeting rule* | `"Inherit"` (Game's choice), `"InheritPerAttack"` (Game's choice, per attack), `"LowestPopulation"` (Lowest population), `"FewestTroops"` (Fewest troops), `"LowestCombatPower"` (Weakest army), `"Random"` (Random), `"LastAggressor"` (Last attacker), or `{ Choice, UntilDefeated?, Provocation? }` | Chooses the attack opponent. New rules keep one target for the whole attack, or until defeated with `UntilDefeated: true`; `Provocation` overrides thresholds for `LastAggressor`. |
| `AttackTargetCommitment` — *Attack target retention* | `"Default"`, `"PerAttack"` (For the whole attack), `"UntilDefeated"` (Until defeated) | Compatibility field for keeping a target; replaced by combined `AttackTargetPolicy` objects and `InheritPerAttack`. |
| `AttackActivation` — *When to attack* | `"Immediate"` (Immediate), `"AfterProvocation"` (After provocation) | `AfterProvocation` holds back all raids and main attacks until an enemy hurts this AI enough to trigger provocation. |
| `ProvocationRules` — *Provocation thresholds* | `{ ThreatPower, CombatTicks, LossPower, WindowTicks }` (`100`, `200`, `100`, `800`) | Defines what counts as an attack on this AI for `AfterProvocation`, `LastAggressor`, and `HomeUnderThreat`. |
| **Sieges** | | |
| `SafeSiegePlacement` — *Safe siege placement* | `true`, `false` (`false`) | Skips occupied tiles and protects own troops when placing siege tents. Turned on automatically by the advanced siege fields below unless set explicitly to `false`. |
| `ActualSiegeResourcePayment` — *Pay siege resource costs* | `true`, `false` (`false`) | Siege engines (including defensive ones) must pay their configured materials and gold before construction. |
| `CoordinatedSiegeHarassment` — *Coordinated siege harassment* | `true`, `false` (`false`) | Gathers harassing catapults and fire ballistas on one side of the target castle and advances them together. |
| `SiegeHarassMinEngines` — *Minimum engines for harassment* | `0`–`20` (`3`) | Ready harassing engines waited for before advancing together (`0` or `1` sends a single engine). |
| `LargerSiegeForces` — *Larger siege forces* | `true`, `false` (`false`) | Repeats `SiegeEngine1`–`SiegeEngine8` in the siege camp while free engineers and group slots remain. |
| `AICTactics_SiegeTowerCrew` — *Siege tower crew* | `true`, `false` (launcher `siegeTowerCrew`, default `false`) | Boards siege defence troops onto wall-bound siege towers (stronger fighters first). Needs climbable towers in Improved Siegeengines. |
| `AICTactics_BuildingParts` — *Building share* | `0`–`100` (launcher `attackWave`, default off, `N` = `1` when on) | In the wall assault, of every `6 + N` targets, `4` are walls, `2` are towers or gatehouses, and `N` are buildings. After a breach, every attack group but the backup goes for the lord. Each AI keeps its own step in the cycle. Replaces UCP2-Legacy's **More active AI attacks** (`ai_attackwave`), which AIC Tactics requires off; its slider value `V` is `N = V − 6`. |
| `AICTactics_SiegeScreen` — *Siege defence escort* | `"Native"` (Native), `"EngineApproach"` (Ahead of siege engines) (launcher `siegeScreen`, default `"Native"`) | Where siege defence groups stand while siege engines work (march and siege camp, before the wall assault). `Native` walks groups together from engine to engine; `EngineApproach` spreads them across separate engines, melee ahead and ranged beside them. |
| `AICTactics_SiegeScreenForward` — *Siege defence lead (tiles)* | `0`–`10` (`4`) | Tiles ahead of each siege engine (toward the target keep) where melee siege defence stands. Ranged groups stay at the engine. |
| `AICTactics_SiegeScreenExtraGroups` — *Extra siege defence groups* | `0`–`6` (`0`) | Splits siege defence into up to 6 more groups to guard separate engines while they work. No troops are added; every group keeps at least *Minimum group size*, and all rejoin before the wall assault or on retreat. |
| **Patrols** | | |
| `AICTactics_PatrolMode` — *Patrol mode* | `"Vanilla"` (One group), `"Spread"` (Spread around the castle), `"Routes"` (Smart routes) (launcher `patrolMode`, default `"Vanilla"`) | How attack patrols move around the target castle before the breach. `Vanilla`: only the first patrol group goes and the other patrol fields do not apply. `Spread`: all patrol groups spread evenly on the ring and circle in the same direction. `Routes`: groups circle both ways, sweep the front, and step around stuck spots (falling back to native search briefly after stalls). |
| `AICTactics_PatrolExtraGroups` — *Extra patrol groups* | `0`–`6` (`0`) | Splits the AI's patrol troops into this many more groups without adding troops. A group splits off only while every group keeps at least *Minimum group size* troops; the first group always patrols, and extra groups rejoin on breach or retreat. |
| `AICTactics_PatrolMinSize` — *Minimum group size* | `1`–`50` (`4`) | Fewest troops each group must keep when splitting extra patrol or siege defence groups. |
| `AICTactics_PatrolRadius` — *Ring distance (tiles)* | `4`–`100` (`12`) | Walking distance outside the target's walls, towers, and gatehouses where `Spread` and `Routes` patrols circle (`12` matches the game's patrol distance). |
| **Lord hunt** | | |
| `AICTactics_LordHuntRetarget` — *Follow hiding lord* | `true`, `false` (launcher `lordHuntRetarget`, default `false`) | Against a human player: when the lord hides inside an ally's castle no attack troop can reach, moves the siege there (skipping rally if already marching or assaulting). Off: never attacks an ally's castle. While on, the breach counts only once a troop can reach the lord; until then, walls stay under assault. |
| `AICTactics_LordHuntSiege` — *Siege target on split* | `"HidingCastle"` (Shelter castle), `"HomeCastle"` (Home castle) (`"HidingCastle"`) | When the hiding lord's own castle still stands and the army splits, chooses which castle gets the siege engines. The other castle gets the split troops. |
| `AICTactics_LordHuntShare` — *Lord hunt share (%)* | `0`–`100` (launcher `lordHuntShare`, default `0`) | Whenever a human lord is off his keep and reachable, sends this share (rounded up) of attack troops — main army first, then siege defence, vanguard, assassins, backup, engage, and patrols; **not** engineers, diggers, laddermen, tunnellers, or siege crews — straight after him while others keep assaulting, also before the breach and on top of the post-breach rush. If those hunters die while reaching him, the rest go once as wave 2. Stepping onto any keep or out of reach pauses the hunt and restarts at wave 1 next time he is reachable. Above `0`, walls stay under assault until a troop can reach him. |
| `AICTactics_LordHuntSplitShare` — *Split share (%)* | `0`–`100` (`50`) | While the hiding lord's own castle still stands, this share of the main army keeps attacking the castle without siege engines. `0` sends no split troops. |
| `AICTactics_LordHuntBreachBuildings` — *Building share after breach* | `true`, `false` (`false`) | When lord hunt is active (`Follow hiding lord` on or `Lord hunt share > 0`) and the AI has a building share, keeps `Building share` going after the breach for the main army, siege defence, vanguard, and assassins while the rest rush the lord. |
| **Ally support** | | |
| `AICTactics_AllyRelief` — *Ally troop relief* | `true`, `false` (launcher `allyRelief`, default `false`) | Sends idle attack troops to the most threatened ally (human or AI) while this AI is idle and safe at home, and serves human help requests the same way. Off: sends all attack troops on human request, nothing for AI allies. |
| `AICTactics_AllyGoods` — *Ally goods and gold* | `true`, `false` (launcher `allyGoods`, default `false`) | Poorer AIs ask stronger, calm allies for goods they cannot buy and for recruit gold; humans get gold only when they ask on the ally screen. Off: game trade only (goods for human allies, no gold or AI-to-AI gifts). |
| `AICTactics_AllyGoldKeep` — *Gold reserve* | `0`–`100000` (`1000`) | Minimum gold this AI keeps for itself before giving any gold to an AI or human ally (an AI still building its castle plan gives no gold). |
| `AICTactics_AllyRecruitGoldBuffer` — *Recruit gold buffer* | `0`–`100000` (`300`) | When weak or under attack, this AI asks allies for gold up to `RecruitGoldThreshold` plus this amount. |
| `AICTactics_AllyGoldSharePercent` — *Spare gold (%)* | `0`–`100` (`25`) | AI-to-AI only: when answering a poorer AI's goods request, adds this share of gold above *Gold reserve* to the gift. Humans get gold only when they ask. |
| `AICTactics_AllyMonthlyGivePercent` — *Monthly gift limit (%)* | `0`–`100` (`30`) | Per giving AI, across all receivers (humans included), caps monthly gifts of each good and gold to this share of stock. Resets every month; `100` removes the limit. |
| `AICTactics_AllyArmySharePercent` — *Relief army share (%)* | `0`–`100` (`75`) | Share of the idle attack army sent as relief (fighters first; engineers, diggers, laddermen, tunnellers, and siege engines stay home first). `0` sends none, even when asked. |
| `AICTactics_AllyReliefGates` — *Open ally gatehouses* | `true`, `false` (`false`) | Holds a walled ally's shut gatehouse open while relief troops enter and leave. |
| `AICTactics_AllyReliefKeep` — *Station on ally keep* | `true`, `false` (`false`; game behaviour `true`) | `true` stations relief on top of the ally's keep; `false` stations relief on the ground at the keep entrance. |
| `AICTactics_AllyReliefMinMonths` — *Min relief stay (months)* | `0`–`120` (`0`) | Minimum months unrequested relief stays before `AllyCalm` sends it home (`0` returns after one calm month). |
| `AICTactics_AllyReliefMaxMonths` — *Max relief stay (months)* | `1`–`120` (`12`) | Maximum months relief stays before returning home even during fighting. |
| `AICTactics_AllyReliefEnds` — *Relief returns when* | List of `"Threatened"` (Own castle threatened), `"WaveReady"` (Own attack ready), `"AllyCalm"` (Ally calm) (all three) | Optional events that call relief home early. **Ally calm** means no enemy army near the ally's keep for a month (enemy combat value below `100` within `32` tiles of the keep for `800` ticks), once *Min relief stay* is reached. Relief always returns on max stay, lost ally, cancelled human request, or no route. |
| `AICTactics_AllyReliefTopUp` — *Refill relief troops* | `true`, `false` (`true`) | `true` sends newly recruited attack troops to keep the relief at its army share; `false` sends only the departure group and keeps later recruits home. |
| `AICTactics_AllyReliefPauseMonths` — *Relief cooldown (months)* | `0`–`120` (`3`) | Months after a relief ends before this AI helps unasked again (human requests ignore it). |

**Accepted legacy fields:**

- `AICTactics_PatrolOrders` and `AICTactics_PatrolFormation`: accepted while `AICTactics_PatrolMode` is absent and mapped (`Native` → `Vanilla`; `AllGroups` + `Routes` → `Routes`; `AllGroups` + `Native`, `Wing`, `Mirror`, or omitted → `Spread`). `Wing` and `Mirror` were removed in 0.0.33.
- `AICTactics_PatrolSpacing`: accepted and ignored (removed in 0.0.33).
- `AICTactics_LordHuntSwitchPercent`: accepted and ignored (removed in 0.0.32).

#### Examples

- **Patrol split:** Saladin with `24` patrol troops, `AICTactics_PatrolMode: "Routes"`, `AICTactics_PatrolExtraGroups: 2`, and `AICTactics_PatrolMinSize: 4` → splits into `3` groups of `8` (nothing is recruited on top; if losses drop the patrol to `10` troops, it trims back to `2` groups so every group keeps at least `4`, and the first group always patrols).
- **Building share:** `AICTactics_BuildingParts: 2` → of every `8` wall-assault picks (`6 + 2`), `4` attack walls, `2` attack towers or gatehouses, and `2` attack buildings. With `AICTactics_LordHuntBreachBuildings: true`, main army, siege defence, vanguard, and assassins keep that same 4/2/2 split after the breach.
- **Attack timeline when a human lord runs out and hides at an ally** (`AICTactics_LordHuntRetarget: true`, `AICTactics_LordHuntSiege: "HidingCastle"`, `AICTactics_LordHuntSplitShare: 50`, `AICTactics_LordHuntShare: 40`):
  1. **March:** The AI marches on the human's home castle. The human lord steps outside his gate into the open; `40%` of reachable attack troops break off as wave 1 to chase him while the rest continue the march.
  2. **Retreat onto a keep:** The lord runs into an ally's castle and climbs onto the ally's keep. Standing on any keep (or going out of reach) **pauses** the hunt and returns the hunters to their attack groups. If he later steps back into reach, a fresh wave 1 starts again.
  3. **Hiding behind closed walls:** The lord stays inside the ally's closed castle where no attack troop can reach him, while his own castle still stands. The siege moves to the ally's castle (`HidingCastle`) with all siege engines, while `50%` of the main army (`SplitShare`) keeps attacking his home castle.
  4. **Wall assault and breach:** Until a troop can reach the lord, the castle does not count as breached and the walls stay under assault. Once the walls fall and a troop can reach the lord, the breach triggers and the army rushes him.
- **Ally spare gold:** A stronger AI has `3000` gold, `AICTactics_AllyGoldKeep: 1000`, and `AICTactics_AllyGoldSharePercent: 25`. When it fills a poorer AI's goods request, it adds `25%` of its `2000` spare gold (`500` gold), capped by `AICTactics_AllyMonthlyGivePercent`. A human ally receives gold only when asking on the ally screen.

Example personality fragment (inside `Personality` or `aic` as described above):

```json
{
  "AICTactics_PatrolMode": "Routes",
  "AICTactics_PatrolExtraGroups": 2,
  "AICTactics_PatrolMinSize": 4,
  "AICTactics_BuildingParts": 2,
  "AICTactics_SiegeScreen": "EngineApproach",
  "AICTactics_LordHuntRetarget": true,
  "AICTactics_LordHuntShare": 40,
  "AICTactics_AllyRelief": true
}
```

Implementation references: [Ox Tethers registration/reset](https://github.com/gynt/ucp-extension-ai-ox-tethers/blob/main/dynamic/aic.lua), [dynamic decisions](https://github.com/gynt/ucp-extension-ai-ox-tethers/blob/main/dynamic/init.lua), [AIV fields and policy](https://github.com/Krarilotus/ucp3-fixes/blob/feature/aic-troop-behavior/aiv-troops-behaviour/behavior/policy.lua), [AIC Tactics schema](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics/blob/main/schema/aic-tactics.schema.json), and [AI Swapper's character AIC reader](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/blob/main/scripts/aic.lua).

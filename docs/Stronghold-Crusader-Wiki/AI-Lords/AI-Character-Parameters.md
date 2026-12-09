# AI Character Parameters (AIC)

Every AI lord has a personality: a set of values that decides how it builds, trades, recruits, defends and attacks. This page lists every value, its unit, what you can set it to, and what it does in the game.

Edit these values with the **[AI Toolkit](https://github.com/Schlossgespensty/AI-Toolkit)** ([latest release](https://github.com/Schlossgespensty/AI-Toolkit/releases/latest)) — the editor for AI characters, castles and values, which updates itself. Download the `windows-x64` zip from its releases page, or edit the files by hand in any text editor.

---

## How AI files work

An AI plugin keeps each lord in its own folder, `resources/ai/<Lord>/`. The lord's values live in `character.json`, which has three sections:

```json
{
  "aic": { "CriticalPopularity": 5000, "AttMaxDefault": 0 },
  "lord": { "Type": "Europ", "DotColour": "Yellow", "DotCount": 2 },
  "startTroops": { "normal": { "EuropArcher": 3, "Tunneler": 2 } }
}
```

* **`aic`** holds the personality values: the game's own 169 values and the values that extensions add.
* **`lord`** sets the lord's type, health multiplier and the strength dots shown in the lord selection.
* **`startTroops`** sets the troops the lord starts a match with.

**AI Swapper** reads the file and **AIC Loader** applies the `aic` values to the game. AIC Loader can also load personality files of its own: an `AICharacters` list whose entries have a `Name` (the lord) and a `Personality` with the same values. Any value you leave out keeps its default: for the game's values, that is the value of the lord you replace in the original game.

For the folder layout and a full walkthrough, see the [AI Editing Tutorial](AI-Editing-Tutorial.md). For how the values work together, see [AI Personality Explained](AI-Personality-Explained.md).

### Reading the tables

* **Popularity** runs from `0` to `10000` (`10000` is 100 popularity, `5000` is 50).
* **Tax levels** run from `0` to `11`. `0` is the largest bribe; `11` is the highest tax.
* **AI days and AI weeks:** the AI plans in a rhythm of days, weeks and months. Some delays count AI days, others AI weeks.
* **Defaults:** every game value defaults to the replaced lord's vanilla value.

### Value names

| Kind | Names |
| :--- | :--- |
| Units | `None`, `Tunneler`, `EuropArcher`, `Crossbowman`, `Spearman`, `Pikeman`, `Maceman`, `Swordsman`, `Knight`, `Ladderman`, `Engineer`, `Monk`, `ArabArcher`, `Slave`, `Slinger`, `Assassin`, `HorseArcher`, `ArabSwordsman`, `FireThrower` |
| Digging units | `None`, `EuropArcher`, `Spearman`, `Pikeman`, `Maceman`, `Engineer`, `Slave` |
| Ranged units | `None`, `EuropArcher`, `Crossbowman`, `ArabArcher`, `Slinger`, `HorseArcher`, `FireThrower` |
| Melee units | `None`, `Spearman`, `Pikeman`, `Maceman`, `Swordsman`, `Knight`, `Slave`, `Assassin`, `ArabSwordsman` |
| Goods | `None`, `Wood`, `Hop`, `Stone`, `Iron`, `Pitch`, `Wheat`, `Bread`, `Cheese`, `Meat`, `Apples`, `Beer`, `Flour`, `Bows`, `Crossbows`, `Spears`, `Pikes`, `Maces`, `Swords`, `LeatherArmors`, `IronArmors` |
| Siege engines | `None`, `Catapult`, `Trebuchet`, `Mangonel`, `Tent`, `SiegeTower`, `BatteringRam`, `Shield`, `TowerBallista`, `FireBallista` |
| Farms | `None`, `WheatFarm`, `HopFarm`, `AppleFarm`, `DairyFarm` |

---

## Game values

These are all 169 values of the original game, grouped into **Economy**, **Military**, and **Unused values** to match the AI Toolkit and launcher.

### Economy

#### Popularity, taxes and rations

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `CriticalPopularity` | Popularity × 100 | `0–10000` | At or below this popularity, the AI pays a small bribe and gives as many rations as its food allows. While below it, the AI also sells all its weapons and armour, and sells other goods down to a quarter of their stock limit (food is kept). Higher triggers emergency bribes and selling earlier. |
| `LowestPopularity` | Popularity × 100 | `0–10000` | At or below this popularity, the AI lowers taxes one step at a time down to `TaxesMin` and gives normal or extra rations until popularity reaches `HighestPopularity`. |
| `HighestPopularity` | Popularity × 100 | `0–10000` | At or above this popularity, the AI raises taxes one step at a time up to `TaxesMax`, as long as popularity is not falling. |
| `TaxesMin` | Tax level | `0–11` | Lowest tax level the AI uses when its popularity is low. `0` is the largest bribe. |
| `TaxesMax` | Tax level | `0–11` (`12` acts as `11`) | Highest tax level the AI uses when its popularity is high. Higher brings in more gold at a greater popularity cost. |
| `DoubleRationsFoodThreshold` | Food | Integer; `0` = off | When the AI has at least this much total food (apples, cheese, meat and bread), it gives double rations. `0` switches double rations off. A low value means the AI nearly always gives double rations. Not used while popularity is at or below `CriticalPopularity`. |

#### Building, farms and workshops

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `WallDecoration` (or `Unknown000`) | Decoration ID | Integer | Kind of flag or decoration the AI places on its castle's flag positions. The original lords use `10` (small flag), `12` (medium flag) or `13` (crusader flag). |
| `BuildInterval` | AI days | Integer | AI days between building steps while the AI has 5000 gold or less. With more gold it builds every AI day. Lower builds faster. |
| `ResourceRebuildDelay` | AI days | Integer | After enemy troops destroy one of its buildings, the AI stops placing new buildings for this many AI days. Higher slows down rebuilding. |
| `Farm1`–`Farm8` | Farm type | Farm name | Order in which the AI builds farm types. After the last filled slot, or at a `None`, it starts again at `Farm1`. A destroyed farm is replaced by the next type in the cycle. |
| `PopulationPerFarm` | Peasants | `0` or more | The AI builds another farm while its population divided by its number of farms is at least this value. Lower builds more farms; the first farm is always allowed. |
| `PopulationPerWoodcutter` | Peasants | `0` or more; `0` = none | Same rule for woodcutters; lower builds more. The AI also stops at 3 woodcutters when the map has 30 wood or less left, and at 6 when it has 90 or less. |
| `PopulationPerQuarry` | Peasants | `0` or more; `0` = none | Same rule for quarries; lower builds more. |
| `PopulationPerIronmine` | Peasants | `0` or more; `0` = none | Same rule for iron mines; lower builds more. |
| `PopulationPerPitchrig` | Peasants | `0` or more; `0` = none | Same rule for pitch rigs; lower builds more. |
| `MaxFarms` | Buildings | Integer | Most farms the AI builds. The original game does not count hop farms; with the AI: Hop Farm Counting Fix it does. |
| `MaxWoodcutters` | Buildings | Integer | Most woodcutters the AI builds. |
| `MaxQuarries` | Buildings | Integer | Most quarries the AI builds. |
| `MaxIronmines` | Buildings | Integer | Most iron mines the AI builds. |
| `MaxPitchrigs` | Buildings | Integer | Most pitch rigs the AI builds. |
| `BlacksmithSetting` | Workshop mode | `Maces`, `Swords`, `Both` | What the AI's blacksmiths make. With `Both`, workshops alternate between swords and maces. |
| `FletcherSetting` | Workshop mode | `Bows`, `Crossbows`, `Both` | What the AI's fletchers make. With `Both`, workshops alternate between bows and crossbows. |
| `PoleturnerSetting` | Workshop mode | `Spears`, `Pikes`, `Both` | What the AI's poleturners make. With `Both`, workshops alternate between spears and pikes. |

#### Stock, buying and selling

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `MaxFood` | Goods (per type) | `-1` or more | Stock limit for each food type (apples, cheese, meat, bread, wheat — per type, not combined). Above this limit plus `MaxResourceVariance`, the AI sells it down to the limit. |
| `MaxWood` | Goods | Integer | Stock limit for wood, used the same way. Higher keeps a larger reserve before selling. |
| `MaxStone` | Goods | Integer | Stock limit for stone, used the same way. |
| `MaxBeer` | Goods | Integer | Stock limit for ale, used the same way. |
| `MaxEquipment` | Weapons / armour (per type) | Integer | Stock limit for each weapon and armour type, per type (not combined). |
| `MaxResourceOther` | Goods (per type) | Integer | Stock limit for each other good: iron, pitch, flour and hops, per type (not combined). |
| `MaxResourceVariance` | Goods | Integer | Extra buffer kept above every stock limit before selling. Higher means fewer, larger sales. |
| `SellResource01`–`SellResource15` | Good | Good name | Goods the AI sells completely as soon as it has them. |
| `MinimumApples`, `MinimumCheese`, `MinimumBread`, `MinimumWheat`, `MinimumHop` | Goods | `-1` or more; `0` or less = never buy | When stock of that good is below this value, the AI plans to buy `TradeAmountFood` of it. |
| `TradeAmountFood` | Goods | Integer | Amount of food, wheat or hops bought in one purchase. Lower makes each purchase cheaper; higher restocks faster. |
| `TradeAmountEquipment` | Weapons / armour | Integer | Amount of a weapon or armour type bought in one purchase. Lower makes each purchase cheaper; higher restocks faster. |

#### Allies and trade

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `AIRequestDelay` (or `Unknown040`) | AI weeks | Integer | After an ally answers a request for goods, the AI waits this many AI weeks before asking again. Lower asks more often. |
| `MinimumGoodsRequiredAfterTrade` | Goods | Integer | The AI only gives a good to an ally if it keeps at least this much afterwards. Higher makes the AI less generous. It never gives gold this way. |

---

### Military

#### Recruitment

Recruit weights never block attacks: once the other roles are full, overflow recruits go to the attack army.

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `RecruitGoldThreshold` | Gold | Integer | Each month, the AI only allows spending on its armies when it has more gold than this. Raids are the exception. Higher keeps more gold for the economy. |
| `RecruitProbDefDefault`, `RecruitProbRaidDefault`, `RecruitProbAttackDefault` | Percent | `0–100` each (sum = `100`) | Chance to recruit a defender, a raider or an attacker in the normal strength state. |
| `RecruitProbDefWeak`, `RecruitProbRaidWeak`, `RecruitProbAttackWeak` | Percent | `0–100` each (sum = `100`) | Same, when the AI counts itself weak. |
| `RecruitProbDefStrong`, `RecruitProbRaidStrong`, `RecruitProbAttackStrong` | Percent | `0–100` each (sum = `100`) | Same, when the AI counts itself strong. |
| `RecruitInterval`, `RecruitIntervalWeak`, `RecruitIntervalStrong` | AI days | `0` or more | AI days between recruitments in the normal, weak and strong state. Lower is faster. At `0`, the AI recruits two units each AI day instead of one. |

#### Defence

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `DefTotal` | Troops | `0` or more | Total number of defenders the AI wants. |
| `DefWalls` | Troops | `0` or more | Number of defenders stationed on the castle's defence positions (the rest guard outside). |
| `DefUnit1`–`DefUnit8` | Unit | Unit name | Defender types recruited in turn from 1 to 8 and back to 1. An empty slot (`None`) starts again at 1. |
| `DefWallPatrolGroups` | Groups | `0` or more | Number of groups that patrol between the castle's defence positions. |
| `DefWallPatrolRallyTime` | AI weeks | `0` or more | AI weeks before a wall patrol moves on to its next position. Lower moves more often. |
| `OuterPatrolGroupsCount` | Groups | `0` or more | Number of defender groups that guard the economy outside the walls. |
| `OuterPatrolGroupsMove` | On / off | `true` or `false` (`1` or `0`) | `true`: outer patrol groups walk between the AI's buildings. `false`: they stay where they are. |
| `OuterPatrolRallyDelay` | AI weeks | `0` or more | AI weeks before outer patrols move on. Lower moves more often. |
| `DefDiggingUnit` | Unit | Digging unit name | Unit the AI uses to dig its own moat (or an ally's moat). |
| `DefDiggingUnitMax` | Troops | `0` or more; `0` = none | Most moat diggers. Troops without a role, such as starting troops, can also be sent to dig, except archers and crossbowmen. |
| `DefSiegeEngineGoldThreshold` | Gold | Integer | Added to the AI's gold when checking whether it can pay for a defensive siege engine in its castle or an engineer for it. A positive value lets it build with less gold than the cost; a negative value makes it keep that much gold on top of the cost. |
| `DefSiegeEngineBuildDelay` | AI days | Integer | AI days the AI waits, with enough gold, before building a siege engine on an empty castle spot. Lower builds faster. |

#### Sorties

Sortie units are groups that leave the castle to fight attackers near the AI's economy. Each AI day, the AI tops up its sortie units before any other recruitment. This does not wait for `RecruitInterval`, but it still needs more gold than `RecruitGoldThreshold`. Engineers, laddermen and tunnelers are never recruited as sortie units.

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `SortieUnitRanged` | Unit | Ranged unit name | Ranged sortie unit. |
| `SortieUnitRangedMin` | Troops | `0` or more | The AI recruits ranged sortie units up to at least this many; the group goes out only once it has this many. |
| `SortieUnitMelee` | Unit | Melee unit name | Melee sortie unit. |
| `SortieUnitMeleeMin` | Troops | `0` or more | The AI recruits melee sortie units up to at least this many; the group goes out only once it has this many. |

#### Raids and harassing siege engines

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `RaidUnitsBase` | Troops | `0` or more | Base size of a raid. On the Extreme trail the size is multiplied by 4/3. |
| `RaidUnitsRandom` | Troops | `0` or more | Random extra raiders, from `0` up to this value. None below 1000 gold; twice as many from 5000 gold. Against a target with less than 500 gold, the raid is instead up to half of `RaidUnitsBase` smaller. |
| `RaidUnit1`–`RaidUnit8` | Unit | Unit name | Raider types recruited in turn from 1 to 8 and back to 1. An empty slot (`None`) starts again at 1. |
| `RaidRetargetDelay` (or `Unknown124`) | AI days | `0` or more | AI days before raiders pick a new target. Lower retargets sooner. |
| `HarassingSiegeEngine1`–`HarassingSiegeEngine8` | Siege engine | `None`, `Catapult`, `FireBallista` | Siege engines sent to harass enemy buildings (fire ballistas also shoot units). |
| `HarassingSiegeEnginesMax` | Engines | `0` or more | Most harassing siege engines on the field at once. |

#### Attacks

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `TargetChoice` | Rule | `Gold`, `Balanced`, `Closest`, `Any`, `Player` | How the AI picks the enemy it attacks once a month. `Gold`: richest enemy. `Balanced`: lowest score of population × 5 + troop value + gold / 100 + distance × 2. `Closest` / `Any`: nearest enemy. `Player`: nearest human player. An ally's request for help comes first. See [AI Targeting Types](AI-Targeting-Types.md). |
| `AttForceBase` | Troops | `0` or more | Base size of the attack army. Higher means larger waves. |
| `AttForceRandom` | Troops | `0` or more | Random extra attackers, from `0` up to this value. Each attack also adds 5 troops per past attack (7 with more than 10000 gold), capped at 200. |
| `AttForceRallyPercentage` | Percent | `0` or more | The attack starts once this share of the army's groups has stopped at the rally point. Higher waits for more groups to gather. |
| `AttAssaultDelay` (or `Unknown130`) | AI weeks | `0` or more | After setting up the siege camp, the army waits this many AI weeks before assaulting. Without siege engines it attacks at once. Higher gives engines longer to bombard first. |
| `AttUnitPatrolRecommandDelay` | AI weeks | `0` or more | When the target lord dies during an attack, the army waits this many AI weeks before going home. Lower retreats sooner. |
| `Unknown132` | Percent | Integer | Chance that the AI coordinates an attack with its allies. Each attack adds 4, up to 90. The lower half of the chance gives the closest coordination. |
| `AttForceSupportAllyThreshold` | Troops | `0` or more | The AI agrees to help an ally, or to attack when an ally asks, only while its attack army has at least this many troops. Engineers do not count when an ally asks for an attack. |
| `Unknown129` | Percent | `0–100` | When an attack ends, the AI counts its army as back home once this share of the army's groups has stopped moving, or after 20 AI weeks. |
| `SiegeEngine1`–`SiegeEngine8` | Siege engine | Siege engine name | Siege engines the AI builds for an attack. |
| `CowThrowInterval` | Stones | `-1` or more | Catapults throw a diseased cow after this many stones. `0`: never. `-1`: only cows. Disabled if the map forbids cow throwing. |

#### Attack army roles

Each time the AI recruits for its attack army, it picks at random one role still below its cap. When every role is full, it recruits `AttUnitMain1`–`AttUnitMain4` in turn without a limit.

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `AttMaxEngineers` | Troops | `0` or more | Most engineers for attack siege engines. The AI wants 4 more for each attack, up to this cap. |
| `AttDiggingUnit` | Unit | Digging unit name | Unit that fills the enemy moat during an attack. |
| `AttDiggingUnitMax` | Troops | `0` or more | Most moat diggers. Only recruited when the target owns more than 5 moat tiles. |
| `AttUnitVanguard` (or `AttUnit2`) | Unit | Unit name | Vanguard unit that leads the assault. |
| `AttUnitVanguardMax` (or `AttUnit2Max`) | Troops | `0` or more | Most vanguard units. |
| `AttMaxAssassins` | Troops | `0` or more | Most assassins. |
| `AttMaxLaddermen` | Troops | `0` or more | Most laddermen. |
| `AttMaxTunnelers` | Troops | `0` or more | Most tunnelers. |
| `AttUnitPatrol` | Unit | Unit name | Unit that patrols around the enemy castle during the attack. |
| `AttUnitPatrolMax` | Troops | `0` or more | Most patrol units. |
| `AttUnitPatrolGroupsCount` | Groups | `0–2` | Number of patrol groups. The game sends only the first group out; AIC Tactics' `AICTactics_PatrolMode` can send all of them. |
| `AttUnitBackup` | Unit | Unit name | Backup unit that stays behind the assault until a path to the keep opens. |
| `AttUnitBackupMax` | Troops | `0` or more | Most backup units. |
| `AttUnitBackupGroupsCount` | Groups | `0–3` | Number of backup groups. |
| `AttUnitEngage` | Unit | Unit name | Unit that goes after enemy troops instead of walls. |
| `AttUnitEngageMax` | Troops | `0` or more | Most engage units. |
| `AttUnitSiegeDef` | Unit | Unit name | Unit that guards the siege engines. |
| `AttUnitSiegeDefMax` | Troops | `0` or more | Most siege guards. |
| `AttUnitSiegeDefGroupsCount` | Groups | `0–2` | Number of siege guard groups. |
| `AttUnitMain1`–`AttUnitMain4` | Unit | Unit name | Main army units, recruited in turn from 1 to 4 and back to 1. An empty slot (`None`) starts again at 1. |
| `AttMaxDefault` | Troops | `0` or more | Main army units the AI may recruit while the other roles are still filling. **`0`:** the AI fills every other role first and then keeps recruiting `AttUnitMain1`–`AttUnitMain4` without a limit, so the attack size scales up over the game. |
| `AttMainGroupsCount` | Groups | `0–8` | Number of groups the main army splits into. |

The game has 2 patrol, 3 backup, 2 siege guard and 8 main army groups. AIC Loader lowers any larger group count to that limit and logs a warning naming the AI.

---

### Unused values

| Field | Unit | Range / values | What it does |
| :--- | :--- | :--- | :--- |
| `Unknown001`–`Unknown005`, `Unknown011`, `Unknown072`, `Unknown073`, `Unknown142` | — | Integer | Unused in the game (no confirmed effect). Leave these at their default. |

---

## Values added by extensions

Some modules add their own `aic` fields. A module field only works while that module is active, so add the module to your plugin's `dependencies` in `definition.yml`. Some modules also have a launcher setting that must allow per-AI values; each section below names it. Fields belong to a personality, not a player slot: players using the same AI share them. Field names and text values are case-sensitive.

| Module | Fields | Section |
| :--- | :--- | :--- |
| [AIC Loader](https://github.com/UnofficialCrusaderPatch/extension-aicloader) | `DefSiegeEngineGoldThreshold_Inversed` | [AIC Loader](#aic-loader) |
| [AIC Tactics](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics) | Recruitment, targets, raids, sieges, patrols, rally, wall assault, lord hunt and ally help | [AIC Tactics](#aic-tactics) |
| [Smarter Buildings](https://github.com/Monsterfisch/smarter-buildings) | `BuildingRepairInterval`, `BuildingRepairMinimumGold` | [Smarter Buildings](#smarter-buildings) |
| [AI: Ox Tethers](https://github.com/gynt/ucp-extension-ai-ox-tethers) | `AIOxTethers_...` | [AI: Ox Tethers](#ai-ox-tethers) |
| [Running Units](https://github.com/gynt/ucp-extension-running-units) | `RunningUnits_...` | [Running Units](#running-units) |
| [AI: AIV Troop Behaviour](https://github.com/Krarilotus/ucp3-fixes/tree/main/aiv-troops-behaviour) | `AIVTroops_...` | [AI: AIV Troop Behaviour](#ai-aiv-troop-behaviour) |
| [AI Swapper](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper) | `lord` and `startTroops` sections | [Lord and starting troops](#lord-and-starting-troops) |

### AIC Loader

Details: [AIC Loader](https://github.com/UnofficialCrusaderPatch/extension-aicloader).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `DefSiegeEngineGoldThreshold_Inversed` | Integer (gold) | — | Sets `DefSiegeEngineGoldThreshold` to the negative of this number. |

### AIC Tactics

AIC Tactics adds per-AI tactics for recruitment, targets, raids, sieges, attack patrols, wall assaults, lord hunts and ally help. Full reference and examples: [AIC Tactics documentation](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics/tree/main/docs).

AIC Tactics needs Crusader or Crusader Extreme 1.41; the launcher installs its dependencies with it. It switches off UCP2-Legacy's **More active AI attacks**, because its own building share does the same job.

When a personality leaves a field out, the module's setting applies (settings shown in the launcher's **Customisations** are marked *Customisations* below). A value set in a personality applies to that personality only.

#### How an attack runs

Every attack has two targets: the walls, until the castle is breached, and the lord.

1. **Rally:** The AI picks an opponent and gathers its attack army near home until `AttForceRallyPercentage` of it is ready. The lord hunt does not run yet.
2. **March and siege camp:** Patrols (`AttUnitPatrol`) circle outside the target's walls, siege guards (`AttUnitSiegeDef`) protect the siege engines and can board siege towers, and the lord hunt starts when a human lord is off his keep and attackers can reach him.
3. **Wall assault:** The army attacks walls, towers, gatehouses and, with a building share, buildings. Extra siege guard groups rejoin first. Against a human player with the lord hunt on (`AICTactics_LordHuntRetarget: true` or `AICTactics_LordHuntShare` above 0), the castle counts as breached only once an attacker can walk or climb to the lord, or he stands on a keep. Until then the wall assault goes on, and the first attack group attacks the wall, tower or gatehouse he stands on.
4. **Breach:** Extra patrol groups rejoin and the army goes for the lord. With a building share, every attack group except backup goes for him.

#### Recruitment

Details: [recruitment-configuration.md](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics/blob/main/docs/recruitment-configuration.md). The recruitment fields below, except the three sortie shares, need `RecruitPolicy: WeightedRoles`; with `Native` they only accept their defaults.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RecruitPolicy` | `Native`, `WeightedRoles` | `Native` | `Native`: the game's recruiter. `WeightedRoles`: recruits by four shares (defence, raid, attack, sortie). Any sortie share above `0` switches this on automatically. |
| `RecruitProbSortieDefault` | `0–100` % | `0` | Sortie share at normal strength; together with the three `RecruitProb...Default` game values it must total `100`. |
| `RecruitProbSortieWeak` | `0–100` % | `0` | Same for the weak strength state. |
| `RecruitProbSortieStrong` | `0–100` % | `0` | Same for the strong strength state. |
| `RecruitConditions` | List of up to 8 rows | Empty | First row whose `When` matches replaces the four shares (`Defense`, `Raid`, `Attack`, `Sortie`, total `100`). `When` can check `Strength` (`Default`, `Weak`, `Strong`) and booleans `HomeUnderThreat`, `AttackActive`, `DefenseIncomplete`, `EquipmentSurplus`. |
| `DefRecruitComposition` | `Native`, `PreserveSlots` | `Native` | `PreserveSlots`: hires each defender type in proportion to how many `DefUnit1`–`DefUnit8` slots list it. |
| `RecruitInitialDefenseMonths` | `0–30` months, or `Native` | `Native` | Months at match start in which the AI fills defence before raids and the main army. `0` removes the wait; `Native` uses the game's 6 months (or UCP2-Legacy's setting). |

#### Targets and attack timing

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AttackTargetPolicy` | `Inherit`, `InheritPerAttack`, `LowestPopulation`, `FewestTroops`, `LowestCombatPower`, `Random`, `LastAggressor`, or `{Choice, UntilDefeated, Provocation}` | `Inherit` | How the AI picks its opponent. `Inherit` uses `TargetChoice`; `InheritPerAttack` keeps it for the whole attack. `LastAggressor` picks the last attacker that triggered `ProvocationRules`. Other choices hold one target per attack, or until defeated with `UntilDefeated: true`. `Provocation` overrides `ProvocationRules` for `LastAggressor`. |
| `AttackTargetCommitment` | `Default`, `PerAttack`, `UntilDefeated` | `Default` | Older way to set target duration; new files should use `InheritPerAttack` or `UntilDefeated` inside `AttackTargetPolicy`. |
| `AttackActivation` | `Immediate`, `AfterProvocation` | `Immediate` | `AfterProvocation`: waits until attacked in a qualifying way before launching attacks or raids. |
| `ProvocationRules` | `ThreatPower` `1–100000`, `CombatTicks` `1–9600`, `LossPower` `1–100000`, `WindowTicks` `32–9600` (multiple of 32, ≥ `CombatTicks`) | `100`, `200`, `100`, `800` | What counts as an attack on the AI: enemy power near home, fighting duration, or losses within `WindowTicks`. Non-default values need `AfterProvocation`, `LastAggressor`, or a `HomeUnderThreat` rule. |
| `AttackPreparation` | `Native`, `DuringAttack` | `Native` | `DuringAttack`: raises the next attack wave at home while the current army attacks (keeping the target for that attack). Group counts must stay within the game's limits. |

#### Raids

With `RaidTargetPolicy: Native`, the other raid fields only accept their defaults.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RaidTargetPolicy` | `Native`, `NearestReachable`, `Opportunistic`, `RandomNearby` | `Native` | Which buildings raids target: game default, nearest reachable, best value vs. risk, or a random reachable building followed by nearby ones. Blocked raiders pick another reachable building or go home. |
| `RaidGroupCount` | `1–4` groups | `1` | Splits the raid force into this many groups without recruiting extra troops. |
| `RaidMinGroupSize` | `1–256` troops | `4` | Fewest troops a raid group needs before leaving. |
| `RaidFocus` | `Any`, `Food`, `Industry`, `HighValue`, or `{Food, Industry, HighValue}` (sum ≤ `100` %) | `Any` | Building category raids prefer (needs `Opportunistic` or `RandomNearby`). Unassigned percent goes to any building. |
| `RaidRiskTolerance` | `Low`, `Medium`, `High` | `Medium` | Enemy defence strength a raid accepts near a target: a quarter, half, or twice its own strength (`Low` also avoids defence buildings). |
| `RaidEnemyScope` | `PrimeTarget`, `AnyEnemy` | `PrimeTarget` | Raid only the main opponent, or any enemy (without changing the main army's target). |

#### Sieges

Details: [configuration-siege.md](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics/blob/main/docs/configuration-siege.md).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `SafeSiegePlacement` | `true` or `false` | `false` | Keeps friendly units clear of siege building sites. `ActualSiegeResourcePayment`, `CoordinatedSiegeHarassment` and `LargerSiegeForces` require it and cannot be combined with `false`. |
| `ActualSiegeResourcePayment` | `true` or `false` | `false` | The AI must have and pay the materials and gold a siege engine costs, including engines in its own castle. |
| `CoordinatedSiegeHarassment` | `true` or `false` | `false` | Harassing catapults and fire ballistas gather on one side of the target castle and advance together. |
| `SiegeHarassMinEngines` | `0–20` engines | `3` | Harassing engines ready before they advance together (`0` or `1` lets single engines go). |
| `LargerSiegeForces` | `true` or `false` | `false` | Repeats `SiegeEngine1`–`SiegeEngine8` while free attack engineers and group slots remain. |

#### Attack patrols, siege guards, rally and wall assault

Details: [configuration-attacks.md](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics/blob/main/docs/configuration-attacks.md).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_PatrolMode` | `Vanilla`, `Spread`, `Routes` | Customisations (`Vanilla`) | How patrol groups move before a breach: `Vanilla` sends only group 1 (ignoring other patrol fields); `Spread` spaces all groups evenly clockwise; `Routes` sends groups clockwise, counter-clockwise and across the front. |
| `AICTactics_PatrolExtraGroups` | `0–6` groups | `0` | Extra patrol groups split off during an attack in `Spread`/`Routes` while each keeps `AICTactics_PatrolMinSize` troops. Rejoin at breach or retreat. |
| `AICTactics_PatrolMinSize` | `1–50` troops | `4` | Fewest troops each group keeps when splitting patrol or siege guard groups. |
| `AICTactics_PatrolRadius` | `4–100` tiles | `12` | Walking distance outside the target's walls, towers and gatehouses where `Spread`/`Routes` patrols circle (`12` is vanilla). |
| `AICTactics_SiegeScreen` | `Native`, `EngineApproach` | Customisations (`Native`) | `EngineApproach`: spreads siege guards across siege engines while they work, melee in front and ranged at the engines, until the wall assault. |
| `AICTactics_SiegeScreenForward` | `0–10` tiles | `4` | Distance in front of siege engines, toward the target castle, where melee siege guards stand. |
| `AICTactics_SiegeScreenExtraGroups` | `0–6` groups | `0` | Extra siege guard groups stationed at separate engines while they work (needs `EngineApproach`). Rejoin before the wall assault. |
| `AICTactics_SiegeTowerCrew` | `true` or `false` | Customisations (`false`) | Siege guards board wall-bound siege towers, stronger fighters first (needs climbable siege towers from Improved Siegeengines). |
| `AICTactics_BuildingParts` | `0–100` | Customisations: **Buildings in the wall assault** (off; `1` when on) | Building share `N`: of every `6 + N` wall assault picks, 4 target walls, 2 towers/gatehouses and `N` buildings. With a share, every group except backup goes for the lord after a breach. UCP2-Legacy value `V` equals `N = V - 6`. |
| `AICTactics_CrossFords` | `true` or `false` | `false` | Main attack rally and attack-list distance checks cross walkable fords, so the AI can rally on its own side of a river. |
| `AICTactics_DefenceDistances` | `true` or `false` | `false` | Main attack rally also keeps distance from target walls, gates and towers whose ranged defenders exceed a quarter of the AI's ranged attackers. |

#### Lord hunt

Details: [configuration-lord-hunt.md](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics/blob/main/docs/configuration-lord-hunt.md). Applies only to attacks on human players.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_LordHuntRetarget` | `true` or `false` | Customisations (`false`) | Moves the siege to an ally's castle when the target human lord hides behind walls attackers cannot enter. |
| `AICTactics_LordHuntSiege` | `HidingCastle`, `HomeCastle` | `HidingCastle` | Which castle gets the siege engines when the army splits because the lord's own castle still stands. |
| `AICTactics_LordHuntShare` | `0–100` % | Customisations (`0`) | Share of reachable attack troops (main army first; specialists stay on duty) sent straight after the human lord while he is off his keep. `0` turns the hunt off. |
| `AICTactics_LordHuntSplitShare` | `0–100` % | `50` | Share of the main army sent without siege engines to the other castle when splitting (`0` sends no split troops). |
| `AICTactics_LordHuntBreachBuildings` | `true` or `false` | `false` | Keeps the building share after a breach for main army, siege guards, vanguard and assassins while the rest hunt the lord (requires a building share). |

#### Ally help

Details: [configuration-allies.md](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics/blob/main/docs/configuration-allies.md).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_AllyRelief` | `true` or `false` | Customisations (`false`) | Sends part of the idle attack army to help a threatened ally (human or AI) and answers human help requests. |
| `AICTactics_AllyGoods` | `true` or `false` | Customisations (`false`) | Trades goods and gold with AI allies and sends gold when a human ally asks. |
| `AICTactics_AllyGoldKeep` | `0–100000` gold | `1000` | Gold kept before giving any away (also when a human asks). |
| `AICTactics_AllyRecruitGoldBuffer` | `0–100000` gold | `300` | When weak or threatened, allies top this AI up to `RecruitGoldThreshold` plus this much gold. |
| `AICTactics_AllyGoldSharePercent` | `0–100` % | `25` | Share of spare gold above `AICTactics_AllyGoldKeep` added unasked to a goods gift (`0` adds none; asked gold is still sent). |
| `AICTactics_AllyMonthlyGivePercent` | `0–100` % | `30` | Most of each good (gold included) given away per month (`0` gives nothing, `100` = no limit). |
| `AICTactics_AllyArmySharePercent` | `0–100` % | `75` | Share of the idle attack army sent as relief, rounded up (`0` sends none, even when asked). |
| `AICTactics_AllyReliefGates` | `true` or `false` | `false` | Opens the ally's shut gate for relief troops arriving and leaving. |
| `AICTactics_AllyReliefKeep` | `true` or `false` | `false` | Stations relief troops on the ally's keep (as in vanilla) instead of at its entrance. |
| `AICTactics_AllyReliefMinMonths` | `0–120` months | `0` | Fewest months relief stays before a calm ally sends it home (`0`: home after one calm month). |
| `AICTactics_AllyReliefMaxMonths` | `1–120` months | `12` | Most months relief stays. |
| `AICTactics_AllyReliefTopUp` | `true` or `false` | `true` | New recruits keep the relief at its target share while away (`false`: only the troops that left go). |
| `AICTactics_AllyReliefEnds` | List of `Threatened`, `WaveReady`, `AllyCalm` | All three | Early-return triggers: own home threatened, own attack/wave ready, or ally calm for a month. Without `WaveReady`, the AI recruits and attacks with its remaining home troops. |
| `AICTactics_AllyReliefPauseMonths` | `0–120` months | `3` | Months after a relief before helping unasked again. |

#### Stock limits

Each field gives this AI its own stock limit for one good. Above it the AI sells the rest, as the game does above `MaxResourceOther` or `MaxEquipment`. An empty field keeps that game value. Flour always uses `MaxResourceOther`. With ally goods on, allies send this AI no more than it can keep.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_MaxHops` | `0` or more | `MaxResourceOther` | Most hops the AI keeps before it sells the rest. |
| `AICTactics_MaxIron` | `0` or more | `MaxResourceOther` | Most iron the AI keeps before it sells the rest. |
| `AICTactics_MaxPitch` | `0` or more | `MaxResourceOther` | Most pitch the AI keeps before it sells the rest. |
| `AICTactics_MaxBows` | `0` or more | `MaxEquipment` | Most bows the AI keeps before it sells the rest. |
| `AICTactics_MaxCrossbows` | `0` or more | `MaxEquipment` | Most crossbows the AI keeps before it sells the rest. |
| `AICTactics_MaxSpears` | `0` or more | `MaxEquipment` | Most spears the AI keeps before it sells the rest. |
| `AICTactics_MaxPikes` | `0` or more | `MaxEquipment` | Most pikes the AI keeps before it sells the rest. |
| `AICTactics_MaxMaces` | `0` or more | `MaxEquipment` | Most maces the AI keeps before it sells the rest. |
| `AICTactics_MaxSwords` | `0` or more | `MaxEquipment` | Most swords the AI keeps before it sells the rest. |
| `AICTactics_MaxLeatherArmor` | `0` or more | `MaxEquipment` | Most leather armour the AI keeps before it sells the rest. |
| `AICTactics_MaxMetalArmor` | `0` or more | `MaxEquipment` | Most metal armour the AI keeps before it sells the rest. |

#### Older AIC Tactics fields

Older AI files may still use these fields:

* `AICTactics_PatrolOrders` and `AICTactics_PatrolFormation` map to `AICTactics_PatrolMode` when it is absent (`Native` → `Vanilla`, `AllGroups` + `Routes` → `Routes`, `AllGroups` + any other formation → `Spread`).
* `AICTactics_PatrolSpacing` and `AICTactics_LordHuntSwitchPercent` are accepted and do nothing.

```json
{
  "aic": {
    "AICTactics_PatrolMode": "Routes",
    "AICTactics_PatrolExtraGroups": 2,
    "AICTactics_BuildingParts": 2,
    "AICTactics_SiegeScreen": "EngineApproach",
    "AICTactics_LordHuntRetarget": true,
    "AICTactics_LordHuntShare": 40,
    "AICTactics_AllyRelief": true
  }
}
```

### Smarter Buildings

These fields work while **AI lords repair their buildings** is on in Smarter Buildings (needs `aicloader`). Details: [Smarter Buildings](https://github.com/Monsterfisch/smarter-buildings).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `BuildingRepairInterval` | `1` or more (seconds) | Launcher setting (`60` s) | Seconds at normal game speed between building repair checks for this AI. Lower repairs more often. |
| `BuildingRepairMinimumGold` | `0` or more (gold) | Launcher setting (`2000`) | The AI only repairs a damaged building while its treasury holds more than this much gold. |

### AI: Ox Tethers

These fields work while **AI Ox Tether Control** is on and **AIC settings** is set to **Allow per-AI AIC settings** (the default). Use numbers, not `true` or `false`. Details: [AI: Ox Tethers](https://github.com/gynt/ucp-extension-ai-ox-tethers).

A *linked* ox tether is one whose worker last collected stone from that quarry. The five limits apply only while `AIOxTethers_Logic` is `1`; they stop new ox tethers without removing existing ones. After an AIC reset (for example when AI Swapper replaces a lord), omitted fields fall back to the *After a reset* value rather than Customisations, so set every field your AI relies on.

| Field | Values | Default | After a reset | What it does |
| :--- | :--- | :--- | :--- | :--- |
| `AIOxTethers_DisableInitialOxTether` | `0` or `1` | `1` | `0` | `1`: the AI does not get a free ox tether each time it builds a quarry. |
| `AIOxTethers_Logic` | `0` (game) or `1` (dynamic) | `1` | `0` | `1`: uses the limits below; `0`: game default. |
| `AIOxTethers_MaxOxTethers` | `0–2000` tethers | `100` | `100` | Most ox tethers in total. |
| `AIOxTethers_DynamicMaxOxTethers` | `0–2000` per quarry | `3` | `3` | Most total ox tethers per quarry owned. |
| `AIOxTethers_MinimumOxTethersPerQuarry` | `0–2000` per quarry | `1` | `1` | A quarry with fewer linked ox tethers than this gets one first (keep ≤ maximum). |
| `AIOxTethers_MaximumOxTethersPerQuarry` | `0–2000` per quarry | `6` | `3` | A quarry with this many linked ox tethers gets no more. |
| `AIOxTethers_ThresholdStoneLoad` | `1–48` stone | `20` | `20` | Builds another ox tether when waiting stone divided by linked ox tethers exceeds this value (a full pile is 48). |

### Running Units

These fields work when the unit's switch is on (**Macemen can run**, **Slingers can run**, **Slaves can run** or **Spearmen can run**; all off by default) and the module's rule for that unit allows AI overrides. Use numbers. Details: [Running Units](https://github.com/gynt/ucp-extension-running-units).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RunningUnits_Macemen` | `0` game, `1` run, `2` game | Module rule | `1`: this AI's macemen run. |
| `RunningUnits_Slingers` | `0` game, `1` run, `2` game | Module rule | `1`: this AI's slingers run. |
| `RunningUnits_Slaves` | `0` game, `1` run, `2` game | Module rule | `1`: this AI's slaves run. |
| `RunningUnits_Spearmen` | `0` game, `1` run, `2` walk | Module rule | `1`: this AI's spearmen run. `2`: they walk. |

### AI: AIV Troop Behaviour

These fields take text values and work while **Set AI starting and defender roles** (which needs **Restore missing AI defender positions**) and **Let individual AI personalities override these choices** (default on) are enabled. Priority order: per-troop field → common field → launcher choice → game behaviour. Details: [AI: AIV Troop Behaviour](https://github.com/Krarilotus/ucp3-fixes/tree/main/aiv-troops-behaviour).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AIVTroops_InitialRole` | `defend` | Launcher choice, else game | First job of starting or scenario troops without a job yet: defend castle positions. To make a digging unit dig, use its per-troop field. |
| `AIVTroops_Movement` | `hold`, `patrol` | Launcher choice, else game | Castle defenders hold their position (still fighting) or patrol using `DefWallPatrolGroups` and `DefWallPatrolRallyTime`. |
| `AIVTroops_InitialRole_<Troop>` | `defend`; also `dig` for Engineer, Archer, Spearman, Pikeman, Maceman, Slave | Common field | Same as `AIVTroops_InitialRole`, for one troop type (`dig` falls back to `defend` if no moat can be dug). |
| `AIVTroops_Movement_<Troop>` | `hold`, `patrol` | Common field | Same as `AIVTroops_Movement`, for one troop type. |

`<Troop>` is one of: `Engineer`, `Archer` (Crusader archers), `Crossbowman`, `Spearman`, `Pikeman`, `Maceman`, `Swordsman`, `Knight`, `Slave`, `Slinger`, `Assassin`, `ArabianArcher`, `HorseArcher`, `ArabianSwordsman`, `FireThrower`.

```json
{
  "aic": {
    "AIVTroops_InitialRole": "defend",
    "AIVTroops_InitialRole_Slave": "dig",
    "AIVTroops_Movement": "hold",
    "AIVTroops_Movement_Spearman": "patrol",
    "DefWallPatrolGroups": 2
  }
}
```

---

## Lord and starting troops

These sections sit next to `aic` in `character.json`. Details: [AI Swapper](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `lord.Type` | `Europ`, `Arab` | Vanilla | European or Arabian lord. |
| `lord.StrengthMultiplier` | `0` or more (`1.0` = 100 %) | Vanilla | Health multiplier of the lord (e.g. Rat `0.5`, standard `1.0`, Wolf `1.5`). |
| `lord.DotColour` | `None`, `Blue`, `Yellow` | Vanilla | Colour of the strength dots in the lord selection. |
| `lord.DotCount` | `0–5` dots | Vanilla | Number of strength dots shown in the lord selection. |
| `startTroops.<mode>.<Unit>` | Integer (troops) | Game starting troops | Troops spawned at the keep at match start (`<mode>`: `normal`, `crusader`, `deathmatch`). Setting a mode replaces its starting troops. Units: `EuropArcher`, `Crossbowman`, `Spearman`, `Pikeman`, `Maceman`, `Swordsman`, `Knight`, `Engineer`, `Monk`, `ArabArcher`, `Slave`, `Slinger`, `Assassin`, `HorseArcher`, `ArabSwordsman`, `FireThrower`, `FireBallista`. (`Unknown` is accepted from old files and does nothing.) |
| `startTroops.<mode>.Tunneler` | `0–2499` troops | `0` | Starting tunnelers that join the keep's defence. Needs AI Swapper 1.5.0 or newer; loading a saved game adds none. |

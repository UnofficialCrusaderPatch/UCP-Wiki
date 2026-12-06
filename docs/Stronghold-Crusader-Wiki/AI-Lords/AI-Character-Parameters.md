# AI Character Parameters (AIC)

Every AI lord has a personality: a set of values that decides how it builds, trades, recruits, defends and attacks. This page lists every value, what you can set it to, and what it does in the game.

Edit these values with the **[AI Toolkit](https://github.com/Schlossgespensty/AI-Toolkit/releases/latest)**, the official editor for UCP AIs. Download the `windows-x64` zip from its latest release; the Toolkit updates itself from there. You can also edit the files by hand in any text editor.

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

* **`aic`** holds the personality values: the game's own values and the values that modules add.
* **`lord`** sets the lord's type and the strength dots shown in the lord selection.
* **`startTroops`** sets the troops the lord starts a match with.

**AI Swapper** reads the file and **AIC Loader** applies the `aic` values to the game. AIC Loader can also load personality files of its own: an `AICharacters` list whose entries have a `Name` (the lord) and a `Personality` with the same values. Any value you leave out keeps its default: for the game's values, that is the value of the lord you replace in the original game ("Vanilla" in the tables below).

For the folder layout and a full walkthrough, see the [AI Editing Tutorial](AI-Editing-Tutorial.md). For how the values work together, see [AI Personality Explained](AI-Personality-Explained.md).

### Values added by modules

Some modules add their own `aic` fields. A module field only works while that module is active, so add the module to your plugin's dependencies in `definition.yml`. Some modules also have a setting that must allow per-AI values; their sections below name it. The fields belong to a personality, not to a player slot: players with the same AI share them. Field names and text values are case-sensitive. Each module's own page has more detail.

| Module | Fields | Section |
| :--- | :--- | :--- |
| [AIC Loader](https://github.com/UnofficialCrusaderPatch/extension-aicloader) | `DefSiegeEngineGoldThreshold_Inversed` | AIC Loader |
| [AIC Tactics](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics) | Recruitment, targets, raids, sieges, attack patrols, lord hunt and ally help | AIC Tactics |
| [AI: Ox Tethers](https://github.com/gynt/ucp-extension-ai-ox-tethers) | `AIOxTethers_...` | AI: Ox Tethers |
| [Running Units](https://github.com/gynt/ucp-extension-running-units) | `RunningUnits_...` | Running Units |
| [AI: AIV Troop Behaviour](https://github.com/Krarilotus/ucp3-fixes/tree/main/aiv-troops-behaviour) | `AIVTroops_...` | AI: AIV Troop Behaviour |
| [AI Swapper](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper) | The `lord` and `startTroops` sections | Lord and starting troops |

### Reading the tables

* **Popularity** runs from 0 to 10000. 10000 is 100 popularity.
* **Tax levels** run from 0 to 11. 0 is the largest bribe, 11 the highest tax.
* **AI days and AI weeks:** the AI plans in a rhythm of days, weeks and months. Some delays count AI days, others AI weeks.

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

These are the 169 values of the original game. Default for all of them: the replaced lord's vanilla value.

### Popularity, taxes and rations

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `CriticalPopularity` | 0–10000 | Vanilla | At or below this popularity, the AI pays a small bribe and gives as many rations as its food allows. While below it, the AI also sells all its weapons and armour, and sells other goods down to a quarter of their stock limit. Food is kept. |
| `LowestPopularity` | 0–10000 | Vanilla | At or below this popularity, the AI lowers taxes one step at a time down to `TaxesMin` and gives normal or extra rations. It keeps doing so until its popularity reaches `HighestPopularity`. |
| `HighestPopularity` | 0–10000 | Vanilla | At or above this popularity, the AI raises taxes one step at a time up to `TaxesMax`, as long as its popularity is not falling. |
| `TaxesMin` | 0–11 | Vanilla | Lowest tax level the AI uses when its popularity is low. 0 is the largest bribe. |
| `TaxesMax` | 0–11 (12 is accepted and acts as 11) | Vanilla | Highest tax level the AI uses when its popularity is high. |
| `DoubleRationsFoodThreshold` | Number; 0 = off | Vanilla | When the AI has at least this much food in total, it gives double rations. 0 switches double rations off. A low value means almost always double rations. Not used while popularity is at or below `CriticalPopularity`. |

### Farms and resource buildings

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `Farm1`–`Farm8` | Farm name | Vanilla | The order in which the AI builds farm types. After the last filled slot, or at a `None`, it starts again at `Farm1`. |
| `PopulationPerFarm` | 0 or more | Vanilla | The AI builds another farm while its population divided by its number of farms is at least this value. The first farm is always allowed. |
| `PopulationPerWoodcutter` | 0 or more; 0 = none | Vanilla | Same rule for woodcutters. The AI also stops at 3 woodcutters when the map has 30 wood or less left, and at 6 when it has 90 or less. |
| `PopulationPerQuarry` | 0 or more; 0 = none | Vanilla | Same rule for quarries. |
| `PopulationPerIronmine` | 0 or more; 0 = none | Vanilla | Same rule for iron mines. |
| `PopulationPerPitchrig` | 0 or more; 0 = none | Vanilla | Same rule for pitch rigs. |
| `MaxFarms` | Number | Vanilla | Most farms the AI builds. The original game does not count hop farms; with the AI: Hop Farm Counting Fix it does. |
| `MaxWoodcutters` | Number | Vanilla | Most woodcutters the AI builds. |
| `MaxQuarries` | Number | Vanilla | Most quarries the AI builds. |
| `MaxIronmines` | Number | Vanilla | Most iron mines the AI builds. |
| `MaxPitchrigs` | Number | Vanilla | Most pitch rigs the AI builds. |
| `BuildInterval` | Number | Vanilla | AI days between the AI's building steps while it has 5000 gold or less. With more gold it builds every AI day. Lower is faster. |
| `ResourceRebuildDelay` | Number | Vanilla | After enemy troops destroy one of its buildings, the AI stops placing new buildings for this many AI days. |

### Stock, buying and selling

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `MaxFood` | -1 or more | Vanilla | Stock limit for each food type. When a food type is above this limit plus `MaxResourceVariance`, the AI sells it down to the limit. |
| `MaxWood` | Number | Vanilla | Stock limit for wood, used the same way. |
| `MaxStone` | Number | Vanilla | Stock limit for stone, used the same way. |
| `MaxBeer` | Number | Vanilla | Stock limit for ale, used the same way. |
| `MaxEquipment` | Number | Vanilla | Stock limit for each weapon and armour type. |
| `MaxResourceOther` | Number | Vanilla | Stock limit for each other good: iron, pitch, flour and hops. |
| `MaxResourceVariance` | Number | Vanilla | Extra amount the AI keeps above every stock limit before it sells. |
| `SellResource01`–`SellResource15` | Good name | Vanilla | Goods the AI sells completely as soon as it has them. |
| `MinimumApples`, `MinimumCheese`, `MinimumBread`, `MinimumWheat`, `MinimumHop` | -1 or more; 0 = never buy | Vanilla | When the AI has less of that good than this value, it plans to buy `TradeAmountFood` of it. |
| `TradeAmountFood` | Number | Vanilla | Amount of food, wheat or hops the AI buys at once. |
| `TradeAmountEquipment` | Number | Vanilla | Amount of a weapon or armour type the AI buys at once. |
| `BlacksmithSetting` | `Maces`, `Swords`, `Both` | Vanilla | What the AI's blacksmiths make. |
| `FletcherSetting` | `Bows`, `Crossbows`, `Both` | Vanilla | What the AI's fletchers make. |
| `PoleturnerSetting` | `Spears`, `Pikes`, `Both` | Vanilla | What the AI's poleturners make. |

### Allies and trade

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AIRequestDelay` (or `Unknown040`) | Number | Vanilla | After an ally answers a request for goods, the AI waits this many AI weeks before it asks again. |
| `MinimumGoodsRequiredAfterTrade` | Number | Vanilla | The AI only gives a good to an ally if it keeps at least this much of it afterwards. It never gives gold this way. |

### Recruitment

The recruitment shares never stop attacks: once the other roles are full, further recruits go to the attack army.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RecruitGoldThreshold` | Number | Vanilla | Each month, the AI only allows spending on its armies when it has more gold than this. Raids are the exception. |
| `RecruitProbDefDefault`, `RecruitProbRaidDefault`, `RecruitProbAttackDefault` | 0–100 each; the three must add up to 100 | Vanilla | Chance to recruit a defender, a raider or an attacker in the normal state. |
| `RecruitProbDefWeak`, `RecruitProbRaidWeak`, `RecruitProbAttackWeak` | Same | Vanilla | Same, when the AI counts itself weak. |
| `RecruitProbDefStrong`, `RecruitProbRaidStrong`, `RecruitProbAttackStrong` | Same | Vanilla | Same, when the AI counts itself strong. |
| `RecruitInterval`, `RecruitIntervalWeak`, `RecruitIntervalStrong` | 0 or more | Vanilla | AI days between recruitments in the normal, weak and strong state. Lower is faster. At 0 it recruits two units each AI day instead of one. |

### Defence

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `DefTotal` | 0 or more | Vanilla | Number of defenders the AI wants. |
| `DefWalls` | 0 or more | Vanilla | Number of defenders that stand on the castle's defence positions. |
| `DefUnit1`–`DefUnit8` | Unit name | Vanilla | Defender types the AI recruits, in turn from 1 to 8 and back to 1. An empty slot starts again at 1. |
| `DefWallPatrolGroups` | 0 or more | Vanilla | Number of groups that patrol between the castle's defence positions. |
| `DefWallPatrolRallyTime` | 0 or more | Vanilla | AI weeks before a wall patrol moves on to its next position. |
| `OuterPatrolGroupsCount` | 0 or more | Vanilla | Number of defender groups that guard the economy outside the walls. |
| `OuterPatrolGroupsMove` | `true` or `false` | Vanilla | `true`: these groups walk between the AI's buildings. `false`: they stay where they are. |
| `OuterPatrolRallyDelay` | 0 or more | Vanilla | AI weeks before the outer patrols move on. |
| `DefDiggingUnit` | Digging unit name | Vanilla | Unit the AI uses to dig its own moat. |
| `DefDiggingUnitMax` | 0 or more; 0 = no moat diggers | Vanilla | Most moat diggers. Troops without a role, such as starting troops, can also be sent to dig, except archers and crossbowmen. |
| `DefSiegeEngineGoldThreshold` | Number | Vanilla | Added to the AI's gold when it checks whether it can pay for a siege engine in its castle or an engineer for it. A positive value lets it build with less gold than the cost. A negative value makes it keep that much gold on top of the cost. |
| `DefSiegeEngineBuildDelay` | Number | Vanilla | AI days the AI waits, with enough gold, before it builds a siege engine on an empty place in its castle. |

### Sorties

Sortie units are groups that leave the castle to fight. Each AI day, the AI tops up its sortie units before any other recruitment. This does not wait for `RecruitInterval`, but it needs the same gold as other recruitment (`RecruitGoldThreshold`). Engineers, laddermen and tunnelers are never recruited as sortie units.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `SortieUnitRanged` | Ranged unit name | Vanilla | Ranged sortie unit. |
| `SortieUnitRangedMin` | 0 or more | Vanilla | The AI recruits ranged sortie units up to at least this many; the group goes out only once it has this many. |
| `SortieUnitMelee` | Melee unit name | Vanilla | Melee sortie unit. |
| `SortieUnitMeleeMin` | 0 or more | Vanilla | The AI recruits melee sortie units up to at least this many; the group goes out only once it has this many. |

### Raids and harassing siege engines

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RaidUnitsBase` | 0 or more | Vanilla | Base size of a raid. On the Extreme trail the size is multiplied by 4/3. |
| `RaidUnitsRandom` | 0 or more | Vanilla | Random extra raiders, from 0 up to this value. None below 1000 gold, twice as many from 5000 gold. Against a target with less than 500 gold, the raid is instead up to half of `RaidUnitsBase` smaller. |
| `RaidUnit1`–`RaidUnit8` | Unit name | Vanilla | Raider types the AI recruits, in turn from 1 to 8 and back to 1. An empty slot starts again at 1. |
| `RaidRetargetDelay` (or `Unknown124`) | 0 or more | Vanilla | AI days before raiders get a new target. |
| `HarassingSiegeEngine1`–`HarassingSiegeEngine8` | `None`, `Catapult`, `FireBallista` | Vanilla | Siege engines the AI sends to harass enemy buildings. |
| `HarassingSiegeEnginesMax` | 0 or more | Vanilla | Most harassing siege engines at once. |

### Attacks

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `TargetChoice` | `Gold`, `Balanced`, `Closest`, `Any`, `Player` | Vanilla | How the AI picks the enemy it attacks, once a month. `Gold`: the richest enemy. `Balanced`: the enemy with the lowest score of population × 5 + troop value + gold / 100 + distance × 2. `Closest`: the nearest enemy. `Player`: the nearest human player. `Any`: the nearest enemy. A request for help from an ally comes first. See [AI Targeting Types](AI-Targeting-Types.md). |
| `AttForceBase` | 0 or more | Vanilla | Base size of the attack army. |
| `AttForceRandom` | 0 or more | Vanilla | Random extra attackers, from 0 up to this value. Each attack also adds 5 troops for every attack so far (7 with more than 10000 gold). This extra part is capped at 200. |
| `AttForceRallyPercentage` | 0 or more (percent) | Vanilla | The attack starts once this share of the army's groups has stopped at the rally point. |
| `AttAssaultDelay` (or `Unknown130`) | 0 or more | Vanilla | After the siege camp is set up, the army waits this many AI weeks before the assault. Without siege engines it attacks at once. |
| `AttUnitPatrolRecommandDelay` | 0 or more | Vanilla | When the target lord dies during an attack, the army waits this many AI weeks before it goes home. |
| `Unknown132` | Number (percent) | Vanilla | Chance that the AI coordinates an attack with its allies. Each attack adds 4, up to 90. The lower half of the chance gives the closest coordination. |
| `AttForceSupportAllyThreshold` | 0 or more | Vanilla | The AI agrees to help an ally, or to attack when an ally asks, only while its attack army has at least this many troops. Engineers do not count when an ally asks for an attack. |
| `Unknown129` | 0–100 (percent) | Vanilla | When an attack ends, the AI counts its army as back home once this share of the army's groups has stopped moving, or after 20 AI weeks. |
| `SiegeEngine1`–`SiegeEngine8` | Siege engine name | Vanilla | Siege engines the AI builds for an attack. |
| `CowThrowInterval` | -1 or more | Vanilla | Catapults throw a diseased cow after this many stones. 0: never. -1: only cows. The map setting that forbids cow throwing switches it off. |

### Attack army roles

Each time the AI recruits for its attack army, it picks at random one role that is still below its limit. When every role is full, it recruits `AttUnitMain1` to `AttUnitMain4` in turn, without a limit.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AttMaxEngineers` | 0 or more | Vanilla | Most engineers for the siege engines. The AI wants 4 more for each attack, up to this value. |
| `AttDiggingUnit` | Digging unit name | Vanilla | Unit that fills the enemy moat. |
| `AttDiggingUnitMax` | 0 or more | Vanilla | Most moat diggers. Only recruited when the target owns more than 5 moat tiles. |
| `AttUnitVanguard` (or `AttUnit2`) | Unit name | Vanilla | Vanguard unit. |
| `AttUnitVanguardMax` (or `AttUnit2Max`) | 0 or more | Vanilla | Most vanguard units. |
| `AttMaxAssassins` | 0 or more | Vanilla | Most assassins. |
| `AttMaxLaddermen` | 0 or more | Vanilla | Most laddermen. |
| `AttMaxTunnelers` | 0 or more | Vanilla | Most tunnelers. |
| `AttUnitPatrol` | Unit name | Vanilla | Unit that patrols around the enemy castle during the attack. |
| `AttUnitPatrolMax` | 0 or more | Vanilla | Most patrol units. |
| `AttUnitPatrolGroupsCount` | 0–2 | Vanilla | Number of patrol groups. The game sends only the first group out; AIC Tactics' `AICTactics_PatrolMode` can send all of them. |
| `AttUnitBackup` | Unit name | Vanilla | Backup unit that stays behind the assault. |
| `AttUnitBackupMax` | 0 or more | Vanilla | Most backup units. |
| `AttUnitBackupGroupsCount` | 0–3 | Vanilla | Number of backup groups. |
| `AttUnitEngage` | Unit name | Vanilla | Unit that goes after enemy troops. |
| `AttUnitEngageMax` | 0 or more | Vanilla | Most engage units. |
| `AttUnitSiegeDef` | Unit name | Vanilla | Unit that guards the siege engines. |
| `AttUnitSiegeDefMax` | 0 or more | Vanilla | Most siege guards. |
| `AttUnitSiegeDefGroupsCount` | 0–2 | Vanilla | Number of siege guard groups. |
| `AttUnitMain1`–`AttUnitMain4` | Unit name | Vanilla | Main army units, recruited in turn from 1 to 4 and back to 1. An empty slot starts again at 1. |
| `AttMaxDefault` | 0 or more | Vanilla | Main army units the AI may recruit while the other roles are still filling. **0:** the AI first fills every other role, then keeps recruiting `AttUnitMain1`–`AttUnitMain4` without a limit, so its army keeps growing late in the game. |
| `AttMainGroupsCount` | 0–8 | Vanilla | Number of groups the main army splits into. |

The game has 2 patrol, 3 backup, 2 siege guard and 8 main army groups. AIC Loader lowers a larger group count to that number and logs a warning that names the AI.

### Other game values

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `WallDecoration` (or `Unknown000`) | Number | Vanilla | Kind of flag the AI places on the flag positions of its castle. The original lords use 10, 12 or 13. |
| `Unknown001`–`Unknown005`, `Unknown011`, `Unknown072`, `Unknown073`, `Unknown142` | Number | Vanilla | Leave these at their default. |

---

## AIC Loader

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `DefSiegeEngineGoldThreshold_Inversed` | Number | — | Sets `DefSiegeEngineGoldThreshold` to the negative of this number. |

---

## AIC Tactics

AIC Tactics adds tactics that a personality can choose: how the AI recruits, picks its targets, raids, lays siege, patrols during an attack, hunts the enemy lord and helps its allies. Details and examples: [AIC Tactics documentation](https://github.com/UnofficialCrusaderPatch/extension-aic-tactics/tree/main/docs).

AIC Tactics needs Crusader or Crusader Extreme 1.41; the launcher installs the modules it needs with it. It switches off UCP2-Legacy's **More active AI attacks**, because its own building share does the same job.

When a personality leaves a field out, the module's setting applies. Eight of these settings are in the launcher's **Customisations**, marked *Customisations* below with their default. Plugins can change the others. A value in a personality applies to that personality only.

### How an attack runs

Every attack has two targets: the walls, until the castle is breached, and the lord.

1.  **Rally:** The AI picks an opponent and gathers its attack army near home until `AttForceRallyPercentage` of it is ready. The lord hunt does not run yet.
2.  **March and siege camp:** Patrols (`AttUnitPatrol`) circle outside the target's walls, siege guards (`AttUnitSiegeDef`) protect the siege engines and can board siege towers, and the lord hunt starts when a human lord is off his keep and attackers can reach him.
3.  **Wall assault:** The army attacks walls, towers, gatehouses and, with a building share, buildings. Extra siege guard groups rejoin first. Against a human player with the lord hunt on (`AICTactics_LordHuntRetarget: true` or `AICTactics_LordHuntShare` above 0), the castle counts as breached only once an attacker can walk or climb to the lord, or he stands on a keep. Until then the wall assault goes on, and the first attack group attacks the wall, tower or gatehouse he stands on.
4.  **Breach:** Extra patrol groups rejoin and the army goes for the lord. With a building share, every attack group but the backup goes for him.

### Recruitment

The recruitment fields, except the three sortie shares, need `RecruitPolicy: WeightedRoles`. With `Native` they only accept their defaults.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RecruitPolicy` | `Native`, `WeightedRoles` | `Native` | `Native`: the game decides what to recruit. `WeightedRoles`: the AI picks defence, raid, attack or sortie by four shares. A sortie share above 0 switches to `WeightedRoles` by itself. |
| `RecruitProbSortieDefault` | 0–100 | 0 | Sortie share in the normal state. Together with the three `RecruitProb...Default` game values it must add up to 100. |
| `RecruitProbSortieWeak` | 0–100 | 0 | Same for the weak state. |
| `RecruitProbSortieStrong` | 0–100 | 0 | Same for the strong state. |
| `RecruitConditions` | List of up to 8 rows | Empty | Each row has a `When` and four shares (`Defense`, `Raid`, `Attack`, `Sortie`, together 100). The first row whose `When` matches replaces the shares. `When` can check `Strength` (`Default`, `Weak`, `Strong`) and whether `HomeUnderThreat`, `AttackActive`, `DefenseIncomplete` or `EquipmentSurplus` is `true` or `false`. |
| `DefRecruitComposition` | `Native`, `PreserveSlots` | `Native` | `PreserveSlots`: each defender type gets a share of `DefTotal` in proportion to how many `DefUnit` slots list it. |
| `RecruitInitialDefenseMonths` | 0–30, or `Native` | `Native` | Months at the start of a match in which the AI fills its defence before it recruits raiders and the main army. 0 removes this wait. `Native` uses the game's 6 months, or UCP2-Legacy's setting for it. |

### Targets and attack timing

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AttackTargetPolicy` | `Inherit`, `InheritPerAttack`, `LowestPopulation`, `FewestTroops`, `LowestCombatPower`, `Random`, `LastAggressor`, or `{Choice, UntilDefeated, Provocation}` | `Inherit` | How the AI picks its target. `Inherit` uses `TargetChoice`; `InheritPerAttack` does too, but keeps the target for the whole attack. `LastAggressor` picks the enemy that last attacked it in a way that counts (see `ProvocationRules`). The other rules keep their target for the whole attack, or until that enemy is beaten with `UntilDefeated: true`. `Provocation` sets the `ProvocationRules` here instead and needs `LastAggressor`. |
| `AttackTargetCommitment` | `Default`, `PerAttack`, `UntilDefeated` | `Default` | Older way to set how long the AI keeps its target. In new files, use `InheritPerAttack` or `UntilDefeated` inside `AttackTargetPolicy` instead. |
| `AttackActivation` | `Immediate`, `AfterProvocation` | `Immediate` | `AfterProvocation`: the AI only starts attacks and raids after it has been attacked in a way that counts. |
| `ProvocationRules` | `ThreatPower` 1–100000, `CombatTicks` 1–9600, `LossPower` 1–100000, `WindowTicks` 32–9600 (a multiple of 32, at least `CombatTicks`) | 100, 200, 100, 800 | What counts as an attack on the AI: enemy troop power of at least `ThreatPower` near its home, fighting at its home for `CombatTicks`, or losses of `LossPower`. Each incident counts for `WindowTicks`. Other values than the defaults only work together with `AfterProvocation`, `LastAggressor` or a `HomeUnderThreat` condition. |
| `AttackPreparation` | `Native`, `DuringAttack` | `Native` | `DuringAttack`: while one army attacks, the AI gathers the next one at home, and keeps the target for that attack. The group counts must stay within the game's limits: patrol 2, backup 3, siege guard 2, main 8. |

### Raids

With `RaidTargetPolicy: Native`, the other raid fields only accept their defaults.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RaidTargetPolicy` | `Native`, `NearestReachable`, `Opportunistic`, `RandomNearby` | `Native` | Which buildings raids go for: the game's choice, the nearest one raiders can reach, the best opportunity by value and risk, or a random nearby one, after which the raiders clear the buildings around it. With the three new rules, raiders whose way is blocked try another building they can reach, and go home when there is none. |
| `RaidGroupCount` | 1–4 | 1 | Splits the raid force into this many groups. Recruits no extra troops. |
| `RaidMinGroupSize` | 1–256 | 4 | Fewest troops a raid group needs before it leaves. |
| `RaidFocus` | `Any`, `Food`, `Industry`, `HighValue`, or shares `{Food, Industry, HighValue}` (together at most 100; the rest goes to any building) | `Any` | Kind of building raids prefer. Needs `Opportunistic` or `RandomNearby`. |
| `RaidRiskTolerance` | `Low`, `Medium`, `High` | `Medium` | How much enemy defence near a target a raid accepts: a quarter, half or twice its own strength. `Low` also avoids targets near defence buildings. |
| `RaidEnemyScope` | `PrimeTarget`, `AnyEnemy` | `PrimeTarget` | Raid only the main opponent, or any enemy. The main army's target stays the same. |

### Sieges

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `SafeSiegePlacement` | `true` or `false` | `false` | Keeps the AI's own units out of the way where it builds siege engines. `ActualSiegeResourcePayment`, `CoordinatedSiegeHarassment` and `LargerSiegeForces` switch it on and can't be combined with `false`. |
| `ActualSiegeResourcePayment` | `true` or `false` | `false` | The AI must have and pay the materials and gold a siege engine costs, also for the engines in its own castle. |
| `CoordinatedSiegeHarassment` | `true` or `false` | `false` | Harassing catapults and fire ballistas gather on one side of the target castle and move out together. |
| `SiegeHarassMinEngines` | 0–20 | 3 | How many harassing engines should be ready before they leave together. 0 or 1 lets single engines go. |
| `LargerSiegeForces` | `true` or `false` | `false` | Repeats the AI's siege engine list while free attack engineers and room remain. |

### Attack patrols, siege guards and the wall assault

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_PatrolMode` | `Vanilla`, `Spread`, `Routes` | Customisations (`Vanilla`) | How patrol groups move around the target castle before the breach. `Vanilla`: only the first group patrols, as in the game, and the other patrol fields do nothing. `Spread`: every group circles the castle the same way, evenly spaced. `Routes`: the first group circles one way, the second the other way, the third sweeps along the front, and later groups follow a quarter circle behind. |
| `AICTactics_PatrolExtraGroups` | 0–6 | 0 | Extra patrol groups split off during the attack in `Spread` and `Routes`, as long as each group keeps `AICTactics_PatrolMinSize` troops. No troops are added. They rejoin at the breach or when the attack ends. |
| `AICTactics_PatrolMinSize` | 1–50 | 4 | Fewest troops each group keeps when patrol or siege guard groups split. |
| `AICTactics_PatrolRadius` | 4–100 tiles | 12 | Walking distance outside the target's walls, towers and gatehouses where `Spread` and `Routes` patrols circle. 12 is the game's patrol distance. |
| `AICTactics_SiegeScreen` | `Native`, `EngineApproach` | Customisations (`Native`) | `EngineApproach`: siege guard groups spread over the siege engines while the engines work, melee in front and ranged beside them, until the wall assault starts. `Native` keeps the game's behaviour. |
| `AICTactics_SiegeScreenForward` | 0–10 tiles | 4 | How far in front of the engines, towards the target castle, melee siege guards stand. Ranged guards stay at the engines. |
| `AICTactics_SiegeScreenExtraGroups` | 0–6 | 0 | Extra siege guard groups, each at its own engine, while the engines work. No troops are added. They rejoin before the wall assault. Needs `EngineApproach`. |
| `AICTactics_SiegeTowerCrew` | `true` or `false` | Customisations (`false`) | Siege guards board the AI's siege towers at the walls, stronger fighters first. Needs climbable siege towers from Improved Siegeengines. |
| `AICTactics_BuildingParts` | 0–100 | Customisations: **Buildings in the wall assault** (off; 1 when switched on) | The building share N. Of every 6 + N targets in the wall assault, 4 are walls, 2 are towers or gatehouses and N are buildings. Each AI keeps its own place in this cycle. With a building share, every attack group but the backup goes for the lord after the breach. A **More active AI attacks** value V from UCP2-Legacy is N = V − 6. |

### Lord hunt

These fields work only in attacks on human players.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_LordHuntRetarget` | `true` or `false` | Customisations (`false`) | When the lord hides inside an ally's walls that no attacker can reach, the AI moves its siege to that castle. `false`: it never attacks the ally's castle for this. |
| `AICTactics_LordHuntSiege` | `HidingCastle`, `HomeCastle` | `HidingCastle` | When the lord's own castle still stands and the army splits, which castle gets the siege engines. The other castle gets the split troops. |
| `AICTactics_LordHuntShare` | 0–100 % | Customisations (0) | Share of the attack troops that can reach the lord that go straight for him while he is off his keep, main army first. Engineers, moat diggers, laddermen, tunnelers and siege crews stay on their jobs. If all hunters die on the way, the rest that can reach him go once more. On a keep or out of reach, the hunt pauses and starts again when he can be reached. 0 turns the hunt off. |
| `AICTactics_LordHuntSplitShare` | 0–100 % | 50 | While the lord's own castle still stands, this share of the main army keeps attacking it without siege engines. 0 sends no split troops. |
| `AICTactics_LordHuntBreachBuildings` | `true` or `false` | `false` | With the lord hunt on and a building share, the main army, siege guards, vanguard and assassins keep the building share after the breach, while the rest go for the lord. Without a building share it does nothing. |

### Ally help

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_AllyRelief` | `true` or `false` | Customisations (`false`) | Sends part of the idle attack army to an ally, human or AI, whose home is attacked, and when a human ally asks for help. `false` keeps the game's help. |
| `AICTactics_AllyGoods` | `true` or `false` | Customisations (`false`) | Asks AI allies for goods and gold it can't buy, gives to them, and sends gold to a human ally who asks. `false` keeps the game's trade. |
| `AICTactics_AllyGoldKeep` | 0–100000 | 1000 | Gold the AI keeps before it gives any away, also when a human asks. |
| `AICTactics_AllyRecruitGoldBuffer` | 0–100000 | 300 | When this AI is weak or threatened, its allies top it up to its `RecruitGoldThreshold` plus this much gold. |
| `AICTactics_AllyGoldSharePercent` | 0–100 % | 25 | Share of its gold above `AICTactics_AllyGoldKeep` that the AI adds to a goods gift without being asked. Gold that is asked for is still sent at 0. |
| `AICTactics_AllyMonthlyGivePercent` | 0–100 % | 30 | Most of each good, gold included, that the AI gives away per month. 0 gives nothing, 100 means no limit. |
| `AICTactics_AllyArmySharePercent` | 0–100 % | 75 | Share of the idle attack army sent as relief, rounded up. 0 sends none, also when asked. |
| `AICTactics_AllyReliefGates` | `true` or `false` | `false` | The ally's shut gate opens for the relief troops when they arrive and when they leave. |
| `AICTactics_AllyReliefKeep` | `true` or `false` | `false` | Relief troops stand on the ally's keep, as in the game, instead of at its entrance. |
| `AICTactics_AllyReliefMinMonths` | 0–120 | 0 | Fewest months the relief stays before a calm ally sends it home. 0: home after one calm month. |
| `AICTactics_AllyReliefMaxMonths` | 1–120 | 12 | Most months the relief stays. |
| `AICTactics_AllyReliefTopUp` | `true` or `false` | `true` | New recruits keep the relief at its share while it is away. `false`: only the troops that left go. |
| `AICTactics_AllyReliefEnds` | List of `Threatened`, `WaveReady`, `AllyCalm` | All three | What brings the relief home early: the AI's own home is threatened, its own attack starts or its next wave is ready, or the ally's home has been calm for a month. A lost ally, no route, the longest stay and a withdrawn request always end it. Without `WaveReady`, the AI recruits and attacks with the troops at home. |
| `AICTactics_AllyReliefPauseMonths` | 0–120 | 3 | Months after a relief before the AI helps again without being asked. |

### Older fields

Older AI files may still use these fields:

* `AICTactics_PatrolOrders` and `AICTactics_PatrolFormation` are read as a patrol mode while `AICTactics_PatrolMode` is missing: `PatrolOrders: Native` is `Vanilla`, `AllGroups` with `PatrolFormation: Routes` is `Routes`, and `AllGroups` with any other formation is `Spread`.
* `AICTactics_PatrolSpacing` and `AICTactics_LordHuntSwitchPercent` are accepted and do nothing.

### Examples

* **Patrol split:** 24 patrol troops with `AICTactics_PatrolMode: Routes`, `AICTactics_PatrolExtraGroups: 2` and `AICTactics_PatrolMinSize: 4` split into 3 groups of 8. If losses leave 10 troops, they go back to 2 groups, so that every group keeps at least 4.
* **Building share:** with `AICTactics_BuildingParts: 2`, of every 8 targets in the wall assault, 4 are walls, 2 are towers or gatehouses and 2 are buildings.
* **Spare gold:** an AI with 3000 gold, `AICTactics_AllyGoldKeep: 1000` and `AICTactics_AllyGoldSharePercent: 25` adds 500 gold (25 % of its 2000 spare gold) when it fills a poorer AI's request for goods, within `AICTactics_AllyMonthlyGivePercent`.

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

---

## AI: Ox Tethers

These fields work while the module's **AI Ox Tether Control** is on and its **AIC settings** is **Allow per-AI AIC settings** (the default). With **Use these defaults for every AI**, the launcher values apply to every AI and the fields are ignored. Use numbers, not `true` or `false`. Details: [AI: Ox Tethers](https://github.com/gynt/ucp-extension-ai-ox-tethers).

A *linked* ox tether is one whose worker last collected stone from that quarry. The five limits work only while `AIOxTethers_Logic` is 1. They stop new ox tethers; they don't remove existing ones.

When a personality leaves a field out, the value from **Customisations** applies. When an AI's values are reset, for example when AI Swapper replaces a lord, a field that is left out gets the value under *After a reset* instead. Set every field your AI depends on.

| Field | Values | Default | After a reset | What it does |
| :--- | :--- | :--- | :--- | :--- |
| `AIOxTethers_DisableInitialOxTether` | 0 or 1 | 1 | 0 | 1: the AI does not get an ox tether each time it builds a quarry. |
| `AIOxTethers_Logic` | 0 (game) or 1 (dynamic) | 1 | 0 | 1: the AI decides with the limits below. 0: the game decides. |
| `AIOxTethers_MaxOxTethers` | 0–2000 | 100 | 100 | Most ox tethers in total. |
| `AIOxTethers_DynamicMaxOxTethers` | 0–2000 | 3 | 3 | Most ox tethers per quarry the AI owns, counted over all its quarries. |
| `AIOxTethers_MinimumOxTethersPerQuarry` | 0–2000 | 1 | 1 | A quarry with fewer linked ox tethers than this gets one first. Keep it at or below the maximum. |
| `AIOxTethers_MaximumOxTethersPerQuarry` | 0–2000 | 6 | 3 | A quarry with this many linked ox tethers gets no more. |
| `AIOxTethers_ThresholdStoneLoad` | 1–48 | 20 | 20 | When the stone waiting at a quarry, divided by its linked ox tethers, is above this value, the AI builds another ox tether for it. A full pile is 48. |

The module checks only that each value is a number, not that it is in these ranges.

---

## Running Units

These fields only work when the unit's switch is on (**Macemen can run**, **Slingers can run**, **Slaves can run** or **Spearmen can run**; all off by default) and the module's rule for that unit lets AI personalities choose: **Run by default (allow AI overrides)** or **Use game behaviour by default (allow AI overrides)**. Without a field, that rule applies. Use numbers. Details: [Running Units](https://github.com/gynt/ucp-extension-running-units).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RunningUnits_Macemen` | 0 game, 1 run, 2 game | Module rule | 1: this AI's macemen run. |
| `RunningUnits_Slingers` | 0 game, 1 run, 2 game | Module rule | 1: this AI's slingers run. |
| `RunningUnits_Slaves` | 0 game, 1 run, 2 game | Module rule | 1: this AI's slaves run. |
| `RunningUnits_Spearmen` | 0 game, 1 run, 2 walk | Module rule | 1: this AI's spearmen run. 2: they walk. |

---

## AI: AIV Troop Behaviour

These fields take text values. They work while the module's **Set AI starting and defender roles** is on (it needs **Restore missing AI defender positions**) and **Let individual AI personalities override these choices** is on (the default). The AI uses the first value that is set, in this order: the field for that troop type, the common field, the launcher choice for that troop type, the game's own behaviour. Details: [AI: AIV Troop Behaviour](https://github.com/Krarilotus/ucp3-fixes/tree/main/aiv-troops-behaviour).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AIVTroops_InitialRole` | `defend` | Launcher choice, else game | First job of this AI's starting or scenario troops that have no job yet: defend the castle positions. Troops already in a group keep their job. To make a troop type dig, use its own field. |
| `AIVTroops_Movement` | `hold`, `patrol` | Launcher choice, else game | Defenders on castle positions stay at their position, or patrol between positions using `DefWallPatrolGroups` and `DefWallPatrolRallyTime`. With 0 patrol groups they don't patrol. Holding defenders still fight. |
| `AIVTroops_InitialRole_<Troop>` | `defend`; also `dig` for Engineer, Archer, Spearman, Pikeman, Maceman and Slave | Common field | Same as `AIVTroops_InitialRole`, for one troop type. `dig` sends them to dig moats; troops that can't dig, or find no moat to dig, defend instead. |
| `AIVTroops_Movement_<Troop>` | `hold`, `patrol` | Common field | Same as `AIVTroops_Movement`, for one troop type. |

`<Troop>` is one of: Engineer, Archer (Crusader archers), Crossbowman, Spearman, Pikeman, Maceman, Swordsman, Knight, Slave, Slinger, Assassin, ArabianArcher, HorseArcher, ArabianSwordsman, FireThrower.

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
| `lord.StrengthMultiplier` | 0 or more (1.0 = 100 %) | Vanilla | Health of the lord. |
| `lord.DotColour` | `None`, `Blue`, `Yellow` | Vanilla | Colour of the strength dots in the lord selection. |
| `lord.DotCount` | 0–5 | Vanilla | Number of strength dots. |
| `startTroops.<mode>.<Unit>` | Number | The game's starting troops | Troops at the keep when a match starts. `<mode>` is `normal`, `crusader` or `deathmatch`. A mode you set replaces that mode's starting troops. Units: EuropArcher, Crossbowman, Spearman, Pikeman, Maceman, Swordsman, Knight, Engineer, Monk, ArabArcher, Slave, Slinger, Assassin, HorseArcher, ArabSwordsman, FireThrower, FireBallista. (`Unknown` is still read from old files but does nothing.) |
| `startTroops.<mode>.Tunneler` | 0–2499 | 0 | Starting tunnelers. They join the keep's defence. Needs AI Swapper 1.5.0 or newer. Loading a saved game adds none. |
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

**AI Swapper** reads the file and **AIC Loader** applies the `aic` values to the game. Any value you leave out keeps its default: for the game's values, that is the value of the lord you replace in the original game ("Vanilla" in the tables below).

For the folder layout and a full walkthrough, see the [AI Editing Tutorial](AI-Editing-Tutorial.md). For how the values work together, see [AI Personality Explained](AI-Personality-Explained.md).

### Values added by modules

Some modules add their own `aic` fields. A module field only works while that module is active, so add the module to your plugin's dependencies in `definition.yml`. Each module's own page has more detail.

| Module | Fields | Section |
| :--- | :--- | :--- |
| [AIC Loader](https://github.com/UnofficialCrusaderPatch/extension-aicloader) | `DefSiegeEngineGoldThreshold_Inversed` | AIC Loader |
| [AIC Tactics](https://github.com/Krarilotus/extension-aic-tactics/tree/b1b13dc4441a0906be88a4b1a0d0f6f69c534404/docs) | Recruitment, targets, raids, sieges, attack patrols, lord hunt and ally help | AIC Tactics |
| [AI: Ox Tethers](https://github.com/gynt/ucp-extension-ai-ox-tethers) | `AIOxTethers_...` | AI: Ox Tethers |
| [Running Units](https://github.com/gynt/ucp-extension-running-units) | `RunningUnits_...` | Running Units |
| [AI: AIV Troop Behaviour](https://github.com/Krarilotus/ucp3-fixes/tree/main/aiv-troops-behaviour) | `AIVTroops_...` | AI: AIV Troop Behaviour |
| [AI Swapper](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper) | The `lord` and `startTroops` sections | Lord and starting troops |

### Reading the tables

* **Popularity** runs from 0 to 10000. 10000 is 100 popularity.
* **Tax levels** run from 0 to 11. 0 is the largest bribe, 11 the highest tax.
* **AI weeks:** the AI plans in a rhythm of days, weeks and months. Some delays count AI weeks. How long an AI week lasts in real time is not confirmed yet.
* **"Effect not confirmed yet"** means the game reads the value, but what it does with it has not been checked. The description then says only what the name tells.

### Value names

| Kind | Names |
| :--- | :--- |
| Units | `None`, `Tunneler`, `EuropArcher`, `Crossbowman`, `Spearman`, `Pikeman`, `Maceman`, `Swordsman`, `Knight`, `Ladderman`, `Engineer`, `Monk`, `ArabArcher`, `Slave`, `Slinger`, `Assassin`, `HorseArcher`, `ArabSwordsman`, `FireThrower` |
| Digging units | `None`, `EuropArcher`, `Spearman`, `Pikeman`, `Maceman`, `Engineer`, `Slave` |
| Ranged units | `None`, `EuropArcher`, `Crossbowman`, `ArabArcher`, `Slinger`, `HorseArcher`, `FireThrower` |
| Melee units | `None`, `Tunneler`, `Spearman`, `Pikeman`, `Maceman`, `Swordsman`, `Knight`, `Monk`, `Slave`, `Assassin`, `ArabSwordsman` |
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
| `BuildInterval` | Number | Vanilla | Waiting time between the AI's building steps. Lower is faster. Unit not confirmed yet. |
| `ResourceRebuildDelay` | Number | Vanilla | Waiting time before the AI rebuilds a lost resource building. Unit not confirmed yet. |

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
| `TradeAmountEquipment` | Number | Vanilla | Amount of a weapon or armour type the AI buys at once. Effect not confirmed yet. |
| `BlacksmithSetting` | `Maces`, `Swords`, `Both` | Vanilla | What the AI's blacksmiths make. Effect not confirmed yet. |
| `FletcherSetting` | `Bows`, `Crossbows`, `Both` | Vanilla | What the AI's fletchers make. Effect not confirmed yet. |
| `PoleturnerSetting` | `Spears`, `Pikes`, `Both` | Vanilla | What the AI's poleturners make. Effect not confirmed yet. |

### Allies and trade

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AIRequestDelay` (or `Unknown040`) | Number | Vanilla | After an ally answers a request for goods, the AI waits this many AI weeks before it asks again. |
| `MinimumGoodsRequiredAfterTrade` | Number | Vanilla | The AI only gives a good to an ally if it keeps at least this much of it afterwards. It never gives gold this way. |

### Recruitment

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RecruitGoldThreshold` | Number | Vanilla | Each month, the AI only allows spending on its armies when it has more gold than this. Raids are the exception. |
| `RecruitProbDefDefault`, `RecruitProbRaidDefault`, `RecruitProbAttackDefault` | 0–100 each; the three must add up to 100 | Vanilla | Chance to recruit a defender, a raider or an attacker in the normal state. Effect not confirmed yet. |
| `RecruitProbDefWeak`, `RecruitProbRaidWeak`, `RecruitProbAttackWeak` | Same | Vanilla | Same, when the AI counts itself weak. Effect not confirmed yet. |
| `RecruitProbDefStrong`, `RecruitProbRaidStrong`, `RecruitProbAttackStrong` | Same | Vanilla | Same, when the AI counts itself strong. Effect not confirmed yet. |
| `RecruitInterval`, `RecruitIntervalWeak`, `RecruitIntervalStrong` | 0 or more | Vanilla | Waiting time between recruitments in the normal, weak and strong state. Lower is faster. Effect not confirmed yet. |

### Defence

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `DefTotal` | 0 or more | Vanilla | Number of defenders the AI wants. Effect not confirmed yet. |
| `DefWalls` | 0 or more | Vanilla | Number of defenders that stand on the castle's defence positions. Effect not confirmed yet. |
| `DefUnit1`–`DefUnit8` | Unit name | Vanilla | Defender types the AI recruits. Effect not confirmed yet. |
| `DefWallPatrolGroups` | 0 or more | Vanilla | Number of groups that patrol between the castle's defence positions. |
| `DefWallPatrolRallyTime` | 0 or more | Vanilla | Waiting time before a wall patrol moves on to its next position. Unit not confirmed yet. |
| `OuterPatrolGroupsCount` | 0 or more | Vanilla | Number of defender groups that guard the economy outside the walls. |
| `OuterPatrolGroupsMove` | `true` or `false` | Vanilla | `true`: these groups walk between the AI's buildings. `false`: they stay where they are. |
| `OuterPatrolRallyDelay` | 0 or more | Vanilla | Waiting time before the outer patrols move on. |
| `DefDiggingUnit` | Digging unit name | Vanilla | Unit the AI uses to dig its own moat. Effect not confirmed yet. |
| `DefDiggingUnitMax` | 0 or more; 0 = no moat diggers | Vanilla | Most moat diggers. Archers and crossbowmen never dig. |
| `DefSiegeEngineGoldThreshold` | Number | Vanilla | Gold the AI needs before it builds the siege engines placed in its castle. Effect not confirmed yet. |
| `DefSiegeEngineBuildDelay` | Number | Vanilla | Waiting time before the AI builds or rebuilds its castle siege engines. Effect not confirmed yet. |

### Sorties

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `SortieUnitRanged` | Ranged unit name | Vanilla | Ranged unit sent out to protect the AI's buildings and workers. Effect not confirmed yet. |
| `SortieUnitRangedMin` | 0 or more | Vanilla | Number of ranged sortie units. Effect not confirmed yet. |
| `SortieUnitMelee` | Melee unit name | Vanilla | Melee unit sent out against enemies that attack the AI's buildings. Effect not confirmed yet. |
| `SortieUnitMeleeMin` | 0 or more | Vanilla | Number of melee sortie units. Effect not confirmed yet. |

### Raids and harassing siege engines

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RaidUnitsBase` | 0 or more | Vanilla | Base size of a raid. On the Extreme trail the size is multiplied by 4/3. |
| `RaidUnitsRandom` | 0 or more | Vanilla | Random extra raiders, from 0 up to this value. None below 1000 gold, twice as many from 5000 gold. Against a target with less than 500 gold, the raid is instead up to half of `RaidUnitsBase` smaller. |
| `RaidUnit1`–`RaidUnit8` | Unit name | Vanilla | Raider types the AI recruits. Effect not confirmed yet. |
| `RaidRetargetDelay` (or `Unknown124`) | 0 or more | Vanilla | Waiting time before raiders get a new target. Effect not confirmed yet. |
| `HarassingSiegeEngine1`–`HarassingSiegeEngine8` | `None`, `Catapult`, `FireBallista` | Vanilla | Siege engines the AI sends to harass enemy buildings. Effect not confirmed yet. |
| `HarassingSiegeEnginesMax` | 0 or more | Vanilla | Most harassing siege engines at once. Effect not confirmed yet. |

### Attacks

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `TargetChoice` | `Gold`, `Balanced`, `Closest`, `Any`, `Player` | Vanilla | How the AI picks the enemy it attacks, once a month. `Gold`: the richest enemy. `Balanced`: the enemy with the lowest score of population × 5 + troop value + gold / 100 + distance × 2. `Closest`: the nearest enemy. `Player`: the nearest human player. `Any`: the nearest enemy. A request for help from an ally comes first. See [AI Targeting Types](AI-Targeting-Types.md). |
| `AttForceBase` | 0 or more | Vanilla | Base size of the attack army. |
| `AttForceRandom` | 0 or more | Vanilla | Random extra attackers, from 0 up to this value. Each attack also adds 5 troops for every attack so far (7 with more than 10000 gold). This extra part is capped at 200. |
| `AttForceRallyPercentage` | 0 or more (percent) | Vanilla | The attack starts once this share of the army's groups has stopped at the rally point. |
| `AttAssaultDelay` (or `Unknown130`) | 0 or more | Vanilla | After the siege camp is set up, the army waits this many AI weeks before the assault. Without siege engines it attacks at once. |
| `AttUnitPatrolRecommandDelay` | 0 or more | Vanilla | When the target lord dies during an attack, the army waits this many AI weeks before it goes home. |
| `Unknown132` | 0 or more (percent) | Vanilla | Chance that the AI coordinates an attack with its allies. Each attack adds 4, up to 90. The lower half of the chance gives the closest coordination. |
| `AttForceSupportAllyThreshold` | 0 or more | Vanilla | Army size above which the AI helps its allies. Effect not confirmed yet. |
| `Unknown129` | Number | Vanilla | Used when the game checks how many attack groups have stopped moving. Effect not confirmed yet. |
| `SiegeEngine1`–`SiegeEngine8` | Siege engine name | Vanilla | Siege engines the AI builds for an attack. Effect not confirmed yet. |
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
| `AttUnitPatrolGroupsCount` | 0 or more | Vanilla | Number of patrol groups. The game sends only the first group out; AIC Tactics `AICTactics_PatrolOrders` can send all of them. |
| `AttUnitBackup` | Unit name | Vanilla | Backup unit that stays behind the assault. |
| `AttUnitBackupMax` | 0 or more | Vanilla | Most backup units. |
| `AttUnitBackupGroupsCount` | 0 or more | Vanilla | Number of backup groups. |
| `AttUnitEngage` | Unit name | Vanilla | Unit that goes after enemy troops. |
| `AttUnitEngageMax` | 0 or more | Vanilla | Most engage units. |
| `AttUnitSiegeDef` | Unit name | Vanilla | Unit that guards the siege engines. |
| `AttUnitSiegeDefMax` | 0 or more | Vanilla | Most siege guards. |
| `AttUnitSiegeDefGroupsCount` | 0 or more | Vanilla | Number of siege guard groups. |
| `AttUnitMain1`–`AttUnitMain4` | Unit name | Vanilla | Main army units, recruited in turn from 1 to 4 and back to 1. An empty slot starts again at 1. |
| `AttMaxDefault` | 0 or more | Vanilla | Main army units the AI may recruit while the other roles are still filling. **0:** the AI first fills every other role, then keeps recruiting `AttUnitMain1`–`AttUnitMain4` without a limit, so its army keeps growing late in the game. |
| `AttMainGroupsCount` | 0 or more | Vanilla | Number of groups the main army splits into. |

### Other game values

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `WallDecoration` (or `Unknown000`) | Number | Vanilla | Effect not confirmed yet. |
| `Unknown001`–`Unknown005`, `Unknown011`, `Unknown072`, `Unknown073`, `Unknown142` | Number | Vanilla | No known effect. |

---

## AIC Loader

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `DefSiegeEngineGoldThreshold_Inversed` | Number | — | Sets `DefSiegeEngineGoldThreshold` to the negative of this number. |

---

## AIC Tactics

AIC Tactics adds tactics that a personality can choose. Details and examples: [AIC Tactics documentation](https://github.com/Krarilotus/extension-aic-tactics/tree/b1b13dc4441a0906be88a4b1a0d0f6f69c534404/docs).

Many AIC Tactics fields also have a setting in the launcher's **Customisations**. When a personality leaves such a field out, the Customisations setting applies; its default is shown in brackets.

### Recruitment

The recruitment fields, except the three sortie shares, need `RecruitPolicy: WeightedRoles`. With `Native` they only accept their defaults.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RecruitPolicy` | `Native`, `WeightedRoles` | `Native` | `Native`: the game decides what to recruit. `WeightedRoles`: the AI picks defence, raid, attack or sortie by four shares. A sortie share above 0 switches to `WeightedRoles` by itself. |
| `RecruitProbSortieDefault` | 0–100 | 0 | Sortie share in the normal state. Together with the three `RecruitProb...Default` game values it must add up to 100. |
| `RecruitProbSortieWeak` | 0–100 | 0 | Same for the weak state. |
| `RecruitProbSortieStrong` | 0–100 | 0 | Same for the strong state. |
| `RecruitConditions` | List of up to 8 rows | Empty | Each row has a `When` and four shares (`Defense`, `Raid`, `Attack`, `Sortie`, together 100). The first row whose `When` matches replaces the shares. `When` can check `Strength` and whether `HomeUnderThreat`, `AttackActive`, `DefenseIncomplete` or `EquipmentSurplus` is true or false. |
| `DefRecruitComposition` | `Native`, `PreserveSlots` | `Native` | `PreserveSlots`: each defender type gets a share of `DefTotal` in proportion to how many `DefUnit` slots list it. |
| `RecruitInitialDefenseMonths` | 0–30, or `Native` | `Native` (the game's own start time) | Months at the start of a match in which the AI fills its defence before it recruits raiders and the main army. 0 removes this wait. |

### Targets and attack timing

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AttackTargetPolicy` | `Inherit`, `LowestPopulation`, `FewestTroops`, `LowestCombatPower`, `Random`, `LastAggressor`, or `{Choice, UntilDefeated, Provocation}` | `Inherit` | How the AI picks its target. `Inherit` uses `TargetChoice`. `LastAggressor` picks the enemy that last attacked it in a way that counts (see `ProvocationRules`). With `UntilDefeated: true` the AI keeps its target until that enemy is beaten; otherwise it picks again for each attack. `Provocation` sets the `ProvocationRules` here instead and needs `LastAggressor`. |
| `AttackTargetCommitment` | `Default`, `PerAttack`, `UntilDefeated` | `Default` | Older way to set how long the AI keeps its target. In new files, set `UntilDefeated` inside `AttackTargetPolicy` instead. |
| `AttackActivation` | `Immediate`, `AfterProvocation` | `Immediate` | `AfterProvocation`: the AI only starts attacks and raids after it has been attacked in a way that counts. |
| `ProvocationRules` | `ThreatPower` 1–100000, `CombatTicks` 1–9600, `LossPower` 1–100000, `WindowTicks` 32–9600 (a multiple of 32, at least `CombatTicks`) | 100, 200, 100, 800 | What counts as an attack on the AI: enemy troop power of at least `ThreatPower` near its home, fighting at its home for `CombatTicks`, or losses of `LossPower`. Each incident counts for `WindowTicks`. Other values than the defaults only work together with `AfterProvocation`, `LastAggressor` or a `HomeUnderThreat` condition. |
| `AttackPreparation` | `Native`, `DuringAttack` | `Native` | `DuringAttack`: while one army attacks, the AI gathers the next one at home. The group counts must stay within the game's limits: patrol 2, backup 3, siege guard 2, main 8. |

### Raids

With `RaidTargetPolicy: Native`, the other raid fields only accept their defaults.

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RaidTargetPolicy` | `Native`, `NearestReachable`, `Opportunistic`, `RandomNearby` | `Native` | Which buildings raids go for: the game's choice, the nearest one raiders can reach, the best opportunity, or a random nearby one, after which the raiders clear the buildings around it. |
| `RaidGroupCount` | 1–4 | 1 | Splits the raid force into this many groups. Recruits no extra troops. |
| `RaidMinGroupSize` | 1–256 | 4 | Fewest troops a raid group needs before it leaves. |
| `RaidFocus` | `Any`, `Food`, `Industry`, `HighValue`, or shares `{Food, Industry, HighValue}` (together at most 100; the rest goes to any building) | `Any` | Kind of building raids prefer. Needs `Opportunistic` or `RandomNearby`. |
| `RaidRiskTolerance` | `Low`, `Medium`, `High` | `Medium` | How much enemy defence near a target a raid accepts: a quarter, half or twice its own strength. `Low` also avoids targets near defence buildings. |
| `RaidEnemyScope` | `PrimeTarget`, `AnyEnemy` | `PrimeTarget` | Raid only the main opponent, or any enemy. The main army's target stays the same. |

### Sieges

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `SafeSiegePlacement` | `true` or `false` | Customisations (off) | Keeps the AI's own units out of the way where it builds siege engines. The next three fields switch it on and can't be combined with `false`. |
| `ActualSiegeResourcePayment` | `true` or `false` | Customisations (off) | The AI must have and pay the materials and gold a siege engine costs. |
| `CoordinatedSiegeHarassment` | `true` or `false` | Customisations (off) | Harassing siege engines gather and move out together. |
| `SiegeHarassMinEngines` | 0–20 | Customisations (3) | How many harassing engines should be ready before they leave together. 0 or 1 lets single engines go. |
| `LargerSiegeForces` | `true` or `false` | Customisations (off) | Repeats the AI's siege engine list while free attack engineers and room remain. |
| `SiegeForceMax` | 0–64 | Customisations (0) | Most siege engines in one attack. 0 lets the number of engineers decide. |

### Attack patrols and siege guards

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_PatrolOrders` | `Native`, `AllGroups` | Customisations (`Native`) | `AllGroups` also sends the second attack patrol group into the assault. |
| `AICTactics_PatrolFormation` | `Native`, `Wing`, `Mirror`, `Routes` | Customisations (`Native`) | Where further patrol groups go: in a line beside the first (`Wing`), on the other side of the target keep (`Mirror`), or on routes around and in front of the target castle (`Routes`). |
| `AICTactics_PatrolSpacing` | 4–40 tiles | Customisations (12) | Distance between patrol groups in `Wing` and `Mirror`. |
| `AICTactics_PatrolExtraGroups` | 0–6 | Customisations (0) | Extra patrol groups split off during the attack, as long as each keeps `AICTactics_PatrolMinSize` units. They join again afterwards. |
| `AICTactics_PatrolMinSize` | 1–50 | Customisations (4) | Smallest group a split may leave. |
| `AICTactics_PatrolRadius` | 4–100 tiles | Customisations (12) | Distance from the target castle of the ring that `Routes` patrols walk. |
| `AICTactics_SiegeScreen` | `Native`, `EngineApproach` | Customisations (`Native`) | `EngineApproach`: siege guard groups stand on the siege engines' way in until the assault on the walls starts. |
| `AICTactics_SiegeScreenForward` | 0–10 tiles | Customisations (4) | How far in front of the engines melee siege guards stand. Ranged guards stay at the engines. |
| `AICTactics_SiegeScreenExtraGroups` | 0–6 | Customisations (0) | Extra siege guard groups, each at its own engine, while the engines work. |
| `AICTactics_SiegeTowerCrew` | `true` or `false` | Customisations (`false`) | Siege guards board the AI's siege towers at the walls. |

### Lord hunt

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_LordHuntRetarget` | `true` or `false` | Customisations (`false`) | When the human lord hides inside an ally's walls that the attackers can't enter, the AI besieges that castle. |
| `AICTactics_LordHuntSiege` | `HidingCastle`, `HomeCastle` | Customisations (`HidingCastle`) | Which castle gets the full siege when the army splits. |
| `AICTactics_LordHuntSwitchPercent` | 0–100 % | Customisations (80) | During an attack, the AI only turns to another castle while at least this share of its largest army size is left. |
| `AICTactics_LordHuntShare` | 0–100 % | Customisations (0) | Share of the army that goes for the lord once the way is open. 0 turns the hunt off. |
| `AICTactics_LordHuntSplitShare` | 0–100 % | Customisations (50) | Share of the army sent to the castle that doesn't get the full siege. |

### Ally help

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AICTactics_AllyRelief` | `true` or `false` | Customisations (`false`) | Sends part of the idle attack army to an ally whose home is attacked, or who asks for help. |
| `AICTactics_AllyGoods` | `true` or `false` | Customisations (`false`) | Asks AI allies for goods and gold it can't buy, gives to them, and sends gold to a human ally who asks. |
| `AICTactics_AllyGoldKeep` | 0–100000 | Customisations (1000) | Gold the AI keeps before it gives any away. |
| `AICTactics_AllyRecruitGoldBuffer` | 0–5000 | Customisations (300) | When this AI is weak or threatened, its allies top it up to its `RecruitGoldThreshold` plus this much gold. |
| `AICTactics_AllyGoldSharePercent` | 0–100 % | Customisations (25) | Share of its gold above `AICTactics_AllyGoldKeep` that the AI adds to a gift without being asked. |
| `AICTactics_AllyMonthlyGivePercent` | 0–100 % | Customisations (30) | Most of each good, gold included, that the AI gives away per month. 100 = no limit. |
| `AICTactics_AllyArmySharePercent` | 0–100 % | Customisations (75) | Share of the idle attack army sent as relief. 0 sends none. |
| `AICTactics_AllyReliefGates` | `true` or `false` | Customisations (`false`) | The ally's gate opens for the relief troops when they arrive and when they leave. |
| `AICTactics_AllyReliefKeep` | `true` or `false` | Customisations (`false`) | Relief troops stand on the ally's keep instead of at its entrance. |
| `AICTactics_AllyReliefMinMonths` | 0–12 | Customisations (0) | Fewest months the relief stays before a calm ally sends it home. |
| `AICTactics_AllyReliefTopUp` | `true` or `false` | Customisations (`true`) | New recruits keep the relief at its share while it is away. |
| `AICTactics_AllyReliefEnds` | List of `Threatened`, `WaveReady`, `AllyCalm` | Customisations (all three) | What brings the relief home: the AI's own home is threatened, its own attack is due, or the ally has been calm for a month. |
| `AICTactics_AllyReliefMaxMonths` | 1–12 | Customisations (12) | Most months the relief stays. |
| `AICTactics_AllyReliefPauseMonths` | 0–12 | Customisations (3) | Months after a relief before the AI helps again without being asked. |

---

## AI: Ox Tethers

These fields only work when **AIC settings** is set to **Allow per-AI AIC settings** in the module's Customisations. Use numbers, not `true` or `false`. Details: [AI: Ox Tethers](https://github.com/gynt/ucp-extension-ai-ox-tethers).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AIOxTethers_DisableInitialOxTether` | 0 or 1 | 0 | 1: the AI does not build an ox tether each time it builds a quarry. |
| `AIOxTethers_Logic` | 0 (game) or 1 (dynamic) | 0 | 1: the AI decides with the rules below. |
| `AIOxTethers_MaxOxTethers` | 0–2000 | 100 | Most ox tethers in total. |
| `AIOxTethers_DynamicMaxOxTethers` | 0–2000 | 3 | Most ox tethers for each quarry the AI owns, counted over all its quarries. |
| `AIOxTethers_MinimumOxTethersPerQuarry` | 0–2000 | 1 | A quarry with fewer linked ox tethers than this gets one first. |
| `AIOxTethers_MaximumOxTethersPerQuarry` | 0–2000 | 6 (3 after the AI's values are reset) | A quarry with this many linked ox tethers gets no more. |
| `AIOxTethers_ThresholdStoneLoad` | 1–48 | 20 | When the stone waiting at a quarry, divided by its ox tethers, is above this value, the AI builds another ox tether there. A full pile is 48. |

---

## Running Units

These fields only work when the module's rule for that unit lets AI personalities choose: **Run by default (allow AI overrides)** or **Use game behaviour by default (allow AI overrides)**. Without a field, that rule applies. Use numbers. Details: [Running Units](https://github.com/gynt/ucp-extension-running-units).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `RunningUnits_Macemen` | 0 game, 1 run, 2 game | Module rule | 1: this AI's macemen run. |
| `RunningUnits_Slingers` | 0 game, 1 run, 2 game | Module rule | 1: this AI's slingers run. |
| `RunningUnits_Slaves` | 0 game, 1 run, 2 game | Module rule | 1: this AI's slaves run. |
| `RunningUnits_Spearmen` | 0 game, 1 run, 2 walk | Module rule | 1: this AI's spearmen run. 2: they walk. |

---

## AI: AIV Troop Behaviour

These fields take text values. The AI uses the first value that is set, in this order: the field for that troop type, the common field, the module's setting for that troop type, the module's common setting, the game's own behaviour. Personality fields are ignored when **Let individual AI personalities override these choices** is off. Details: [AI: AIV Troop Behaviour](https://github.com/Krarilotus/ucp3-fixes/tree/main/aiv-troops-behaviour).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `AIVTroops_InitialRole` | `defend`, `dig` | Module setting, else game | First job of this AI's starting or scenario troops that have no job yet: defend castle positions, or dig moats. Only digging units dig, and only when there is moat to dig. |
| `AIVTroops_Movement` | `hold`, `patrol` | Module setting, else game | Defenders on castle positions stay where they are, or patrol between positions using `DefWallPatrolGroups` and `DefWallPatrolRallyTime`. |
| `AIVTroops_InitialRole_<Troop>` | `defend`; also `dig` for Engineer, Archer, Spearman, Pikeman, Maceman and Slave | Common field | Same as `AIVTroops_InitialRole`, for one troop type. |
| `AIVTroops_Movement_<Troop>` | `hold`, `patrol` | Common field | Same as `AIVTroops_Movement`, for one troop type. |

`<Troop>` is one of: Engineer, Archer, Crossbowman, Spearman, Pikeman, Maceman, Swordsman, Knight, Slave, Slinger, Assassin, ArabianArcher, HorseArcher, ArabianSwordsman, FireThrower.

---

## Lord and starting troops

These sections sit next to `aic` in `character.json`. Details: [AI Swapper](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper).

| Field | Values | Default | What it does |
| :--- | :--- | :--- | :--- |
| `lord.Type` | `Europ`, `Arab` | Vanilla | European or Arabian lord. |
| `lord.StrengthMultiplier` | 0 or more (1.0 = 100 %) | Vanilla | Strength of the lord. Effect not confirmed yet. |
| `lord.DotColour` | `None`, `Blue`, `Yellow` | Vanilla | Colour of the strength dots in the lord selection. |
| `lord.DotCount` | 0–5 | Vanilla | Number of strength dots. |
| `startTroops.<mode>.<Unit>` | Number | The game's starting troops | Troops at the keep when a match starts. `<mode>` is `normal`, `crusader` or `deathmatch`. A mode you set replaces that mode's starting troops. Units: EuropArcher, Crossbowman, Spearman, Pikeman, Maceman, Swordsman, Knight, Engineer, Monk, ArabArcher, Slave, Slinger, Assassin, HorseArcher, ArabSwordsman, FireThrower, FireBallista. (`Unknown` is still read from old files but does nothing.) |
| `startTroops.<mode>.Tunneler` | 0–2499 | 0 | Starting tunnelers. They join the keep's defence. Needs AI Swapper 1.5.0 or newer. Loading a saved game adds none. |
# AI Personality Explained

The AI's behavior is more than just a list of parameters; it is a system of priorities and states. Understanding how these systems fit together makes it much easier to design a believable, effective custom AI.

For every individual value, its unit and its allowed range, see [AI Character Parameters (AIC)](AI-Character-Parameters.md). Edit values, castles and characters with the **[AI Toolkit](https://github.com/Schlossgespensty/AI-Toolkit)** ([latest release](https://github.com/Schlossgespensty/AI-Toolkit/releases/latest)) — the editor for AI characters, castles and values, which updates itself.

---

## Unit Recruitment Logic

The AI recruits units through a set of priorities and strength states rather than from one flat list.

### Sortie Priority

**Sortie units come first.** Each AI day, the AI tops up its `SortieUnitRanged` and `SortieUnitMelee` before rolling for defence, raids or attacks. Sortie recruitment does not wait for `RecruitInterval`, though it still needs more gold than `RecruitGoldThreshold`. A sortie group only leaves the castle once it reaches its minimum size (`SortieUnitRangedMin` / `SortieUnitMeleeMin`).

### Recruitment States and Probabilities

After its initial castle is built and basic defences are up, the AI recruits according to its current strength state:

* **Weak:** active when the AI is close to defeat.
* **Default:** mostly active during the early years of a match.
* **Strong:** active once the AI is established (typically once its population and troops pass 40).

In each recruitment step, the AI uses the three `RecruitProb` values for its active state to pick whether to hire a **Defensive**, **Raid**, or **Attack** unit:

* `RecruitProbDef...`
* `RecruitProbRaid...`
* `RecruitProbAttack...`

The three shares for a state must add up to 100. After rolling a category:

* For **defence** (`DefUnit1`–`DefUnit8`) and **raids** (`RaidUnit1`–`RaidUnit8`), the AI takes the next unit in turn from 1 to 8 and back to 1; an empty slot (`None`) restarts at 1.
* For **attacks**, the AI follows the attack army roles described below.

**Recruit weights never block attacks:** once the other roles are full, overflow recruits go to the attack army.

With the **AIC Tactics** module, a personality can add sorties as a fourth weighted share (`RecruitPolicy: WeightedRoles`) and switch shares by situation (`RecruitConditions`). See the [AIC Tactics](AI-Character-Parameters.md#aic-tactics) section of the parameter guide.

### Gold and Recruitment Speed

* **`RecruitGoldThreshold`**: Checked once a month. The AI only allows spending on its armies when it has more gold than this threshold (raids are the exception). Raise it so a lord keeps enough gold for its economy and workshops.
* **`RecruitInterval`** (`RecruitIntervalWeak`, `RecruitIntervalStrong`): AI days between recruitments in each strength state. Lower values recruit faster; at `0`, the AI recruits two units each AI day instead of one.

### The Attack Army

The attack army is split into roles: engineers, moat diggers, vanguard, assassins, laddermen, tunnelers, patrol, backup, engage, siege guards and the main army. Each role has its own unit type and cap.

Each time the AI recruits for its attack army, it picks at random one role that is still below its cap. Once every role is full, it recruits its main army units (`AttUnitMain1`–`AttUnitMain4`) in turn without a limit.

`AttMaxDefault` caps how many main army units the AI may recruit while the other specialist roles are still filling. Setting `AttMaxDefault` to `0` means the AI fills every other role first and then keeps recruiting main units without a limit, so the attack size scales up over the game.

---

## Resource Management

### Popularity, Taxes and Rations

The AI adjusts taxes and rations from three popularity thresholds (where `10000` equals `100` popularity):

* At or below **`CriticalPopularity`**, it pays a small bribe, gives the highest rations it can afford, and sells weapons, armour and surplus goods down to a quarter of their stock limits while keeping food.
* At or below **`LowestPopularity`**, it lowers taxes step by step toward `TaxesMin` and gives normal or extra rations until popularity reaches `HighestPopularity`.
* At or above **`HighestPopularity`**, it raises taxes step by step toward `TaxesMax` as long as popularity is not falling.
* Above `CriticalPopularity`, whenever total food reaches **`DoubleRationsFoodThreshold`** (if not `0`), the AI gives double rations — so a low threshold means the AI nearly always gives double rations.

### Selling Resources

The `SellResource01`–`SellResource15` list is absolute: any good on this list is sold as soon as the AI has it. Putting a resource the AI also needs for workshops or building on this list (for example `Wood`) can trap it in a loop of buying and immediately selling that good.

### Maximum Stock (`Max...`)

The `MaxFood`, `MaxWood`, `MaxStone`, `MaxBeer`, `MaxEquipment` and `MaxResourceOther` fields set target inventory limits per resource type. `MaxResourceVariance` adds a buffer on top: once a good exceeds `MaxValue + MaxResourceVariance`, the AI sells the excess back down to `MaxValue`.

* **Stone:** A good value is typically `[cost of most expensive stone building in AIV] + 10`.
* **Wood:** Should be at least `20`. A good estimate is `[# of wood-using workshops] * 8`.
* **Equipment:** A balanced value is `[# of armories] * 50 / [# of weapon types used]`.

### Aiding Allies

`MinimumGoodsRequiredAfterTrade` controls how generous the AI is with goods: it declines an ally's request if sending those goods would leave it below this stock. `AIRequestDelay` sets how many AI weeks it waits after a fulfilled request before asking again. `AttForceSupportAllyThreshold` sets how large its attack army must be before it sends relief troops or joins an ally's attack request. For expanded ally relief and gold sharing, see the [AIC Tactics](AI-Character-Parameters.md#aic-tactics) section of the parameter guide.

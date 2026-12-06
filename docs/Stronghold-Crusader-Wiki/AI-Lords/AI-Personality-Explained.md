# AI Personality Explained

The AI's behavior is more than just a list of parameters; it's a system of priorities and states. Understanding these systems is key to creating a believable and effective custom AI.

Every value named here is listed in [AI Character Parameters (AIC)](AI-Character-Parameters.md). Edit them with the [AI Toolkit](https://github.com/Schlossgespensty/AI-Toolkit/releases/latest).

## Unit Recruitment Logic

### Recruitment States and Probabilities

After its initial castle is built and basic defenses are up, the AI enters a recruitment cycle based on its perceived power state (Weak, Default, or Strong). In each cycle, it uses the `RecruitProb` values to decide whether to recruit a **Defensive**, **Raid**, or **Attack** unit.

* `RecruitProbDef...`
* `RecruitProbRaid...`
* `RecruitProbAttack...`

These three probabilities for a given state (e.g., `Default`) must add up to 100. The AI "rolls a die" to pick a category, then recruits for that category. For defence (`DefUnit1-8`) and raids (`RaidUnit1-8`) it takes the next unit from the list in turn, from 1 to 8 and back to 1; an empty slot starts again at 1. Attack recruits follow the attack army's roles, described below.

The probabilities never stop attacks: once the other roles are full, further recruits go to the attack army.

Sortie units are recruited separately, before this roll; see Sorties in [AI Character Parameters](AI-Character-Parameters.md).

With the **AIC Tactics** module, a personality can add a fourth category, sorties, and change the shares by situation. See the AIC Tactics section of [AI Character Parameters](AI-Character-Parameters.md).

### Gold and Recruitment Speed

* **`RecruitGoldThreshold`**: Each month, the AI checks its gold. Only when it has more gold than this value does it allow spending on its armies. Raids are the exception. Use it to make sure a lord keeps enough gold for its economy and workshops.
* **`RecruitInterval`**: This controls the speed of recruitment. A higher value means the AI recruits more slowly. Vanilla values are typically low (0-8).

### The Attack Army

The attack army has roles: engineers, moat diggers, vanguard, assassins, laddermen, tunnelers, patrol, backup, engage, siege guards and the main army. Each role has its own unit and limit.

Each time the AI recruits for its attack army, it picks at random one role that is still below its limit. When every role is full, it recruits its main units, `AttUnitMain1` to `AttUnitMain4`, in turn and without a limit.

`AttMaxDefault` is the limit of the main army while the other roles fill up. With `AttMaxDefault: 0`, the AI fills every other role first and then keeps recruiting main units without a limit, so its army keeps growing late in the game.

## Resource Management

The AI's handling of its economy is governed by a set of clear rules.

### Selling Resources

The `SellResource01-15` list is absolute. If a resource is on this list, the AI will sell it immediately upon receiving it. This can cause problems if misconfigured. For example, if you tell an AI to sell `Wood` but it needs wood to build a fletcher's workshop, it might get stuck in a loop of buying and instantly selling wood, draining its gold.

### Maximum Stock (`Max...`)

These values define the AI's target inventory. The `MaxResourceVariance` parameter gives it a small buffer. Once the stock of a resource exceeds `MaxValue + MaxResourceVariance`, the AI will sell the excess.

* **Stone:** A good value is typically `[cost of most expensive stone building in AIV] + 10`.
* **Wood:** Should be at least `20`. A good estimate is `[# of wood-using workshops] * 8`.
* **Equipment:** A balanced value is `[# of armories] * 50 / [# of weapon types used]`.

### Aiding Allies

The `MinimumGoodsRequiredAfterTrade` parameter controls the AI's generosity. When an ally requests goods, the AI checks if sending the requested amount would leave it with less than this minimum value. If so, it denies the request.
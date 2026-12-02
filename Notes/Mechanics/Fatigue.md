---
type: guide
tags:
  - guide/mechanics
source: game data (glossary.json, stats.json, races, abilities, traits)
---

How fatigue builds up and comes back down in battle.

> [!info] Source and limits
> Built from the game's shipped data files. The data gives every **cost**, every **recovery stat** and the **stage names**. The exact stage thresholds, the amount recovered when resting or defending, and the Willpower bonus formula are in the compiled game code, which this wiki doesn't decompile. Those are marked *unknown*. A quick in-game test (watch the fatigue bar) can pin them down.

## The loop

```mermaid
flowchart LR
    A[Act: attacks, abilities,<br/>moving] -- "+ fatigue_cost" --> F((Fatigue))
    F -- "start of your turn:<br/>− Fatigue Recovery" --> F
    R[End turn with AP unspent<br/>= resting] -- "− a lot more" --> F
    D[Defend: 2 AP, ends turn] -- "− a small amount" --> F
    F --> S{Stage}
    S --> Fresh --> Winded --> Tired --> Fatigued --> Exhausted
```

## Gaining fatigue

- **Every action costs fatigue.** Each ability lists its own cost (see any ability page). For example, [[Second Wind (Ability)|Second Wind]] costs 12 and [[Defend]] costs 0.
- **Moving costs fatigue.** [[Second Skin]] ("movement generates no fatigue") and the enemy passive [[Tireless (Enemy Passive)|Tireless]] ("only moving tires it") both confirm it.
- **Sustained auras and songs** charge a cost **every turn** while they're held:

| Aura | Per turn |
|---|---|
| Hymn of Shielding, Song of Valor, Wanderer's Cadence | 4 |
| Dirge of Despair, March of Steel | 5 |
| Firing Line, Heart of the Mountain, Kill Zone, Mocking Anthem | 6 |
| Heart of the Wild | 8 |

  Some specializations, skill traits and magic properties cut an aura's per-turn cost by 1–2.

## Recovering fatigue

| How | Amount | Notes |
|---|---|---|
| Start of each of your turns | **Fatigue Recovery** stat | Always happens |
| Willpower above 40 | Boosts recovery | The data says it helps but gives no formula (*unknown*) |
| **Resting**: end your turn with AP unspent | "Far more" than the per-turn amount | Exact amount, and whether it scales per AP left, is *unknown* |
| **[[Defend]]** (2 AP, ends your turn) | "A small amount" | Also +5 to +15 Melee and Ranged DEF until your next turn. Only usable before attacking or using an ability; moving first is fine |
| Fatigue Restore (gnome), Prayer of Renewal | −16 to an ally | Upgrades raise it to 30 |
| Verdant Wind | −6 per round, radius 3, 3 rounds | Upgrade: 9 per round |
| Fatigue Drain / Sap Stamina | +15 to an enemy, −15 to yourself | Upgrade drains 20 |
| Grand Finale | Clears all allies' fatigue | Once per battle |

**Rule of thumb:** a unit with Willpower above 40 that ends its turn with AP left over recovers fastest. Defend trades that bonus recovery for a smaller one plus defence.

## Stages and penalties

Fresh → Winded → Tired → Fatigued → Exhausted. As fatigue rises, a unit loses **Initiative first** (so it acts less often), then attack, defence and dodge. **Max Fatigue** is where exhaustion penalties begin. The % thresholds between stages and the exact penalties are *unknown* from the data.

- [[Iron Endurance]]: "Can never become Exhausted."
- Immunity (trait): Exhausted is one of the statuses it blocks.

## Race baselines

| Race | Max Fatigue | Fatigue Recovery | Willpower |
|---|---|---|---|
| Arachne | 58 | 6 | 38 |
| Deepkin | 60 | 3 | 65 |
| Dragolin | 68 | 4 | 58 |
| Dark Elf | 55 | 6 | 38 |
| Dwarf | 65 | 4 | 55 |
| Elf | 55 | 6 | 42 |
| Frostborn | 70 | 4 | 55 |
| Gnoll | 70 | 6 | 42 |
| Gnome | 55 | 6 | 40 |
| Goblin | 45 | 5 | 35 |
| Half-Ogre | 72 | 3 | 45 |
| Half-Troll | 70 | 4 | 48 |
| Halfling | 48 | 6 | 40 |
| Human | 50 | 5 | 45 |
| Lizardfolk | 58 | 5 | 45 |
| Minotaur | 72 | 3 | 65 |
| Orc | 65 | 4 | 50 |
| Ratkin | 55 | 5 | 38 |
| Spriggan | 52 | 7 | 38 |
| Stoneman | 60 | 2 | 62 |
| Sylphborne | 58 | 8 | 42 |
| Tiefling | 60 | 5 | 58 |
| Vampling | 60 | 7 | 38 |
| Wild Elf | 62 | 6 | 48 |
| Wolfkin | 65 | 7 | 40 |
| Wraithkin | 58 | 7 | 32 |

Big pools (Half-Ogre, Minotaur) recover slowly; small pools (Halfling, Sylphborne) recover fast. Backgrounds, traits and gear add to all of these.

## Unknown from the data

- The stage thresholds and penalty sizes.
- The exact recovery when resting, and whether it scales per unspent AP.
- The exact recovery from Defend.
- The Willpower-above-40 bonus formula.

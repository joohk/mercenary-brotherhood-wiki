---
type: guide
tags:
  - guide/mechanics
source: game code (modes/tactical/combat_manager.py, combat_constants/timing.py, combat_math.py, ability_resolver.py, gui combat_screen.py)
---

How fatigue builds up in battle, what it costs you, and exactly how much you get back.

> [!info] Source
> Read from the game code of the current Early Access build. The numbers are the game's own constants, so a patch can change them. "Max" below means the unit's **Max Fatigue** stat.

## The loop

```mermaid
flowchart LR
    A["Act<br/>move 3/hex · melee 13 · ranged 11<br/>off-hand 8 · ability costs"] --> F((Fatigue))
    H["Get hit: +8"] --> F
    F --> T["Start of your turn:<br/>recovery"]
    T --> F
    W["End Turn with AP left<br/>= Rest: −10% Max now"] --> F
    D["Defend: −10 now"] --> F
```

## Gaining fatigue

| Source | Fatigue |
|---|---|
| Moving, per hex | **3**, plus the tile's own extra cost. **×2** on snow, **×2** uphill |
| Melee attack (base) | **13** |
| Ranged attack (base) | **11** |
| Off-hand attack | **8** |
| Each hit you **take** | **+8** |
| Abilities | Their listed fatigue cost |
| Sustained auras and songs | 4–8 every turn while held. They drop once you reach the **Fatigued** stage |

Fatigue never goes above Max Fatigue. **Enduring Rage** (awakening) halves attack fatigue. Enemies with **Tireless** pay nothing for attacks or abilities, only for moving. [[Second Skin]] makes movement free.

## Recovery: the formulas

Recovery happens at the **start of each of the unit's turns**. The amount depends on what the unit did at the end of its previous turn.

### 1. Normal turn (used all AP, or attacked until the turn ended)

```
recovery = Fatigue Recovery stat              (5 if the unit has none)
         + bonus fatigue recovery             (backstory traits)
         + 5 if the unit has Second Skin
         + background bonuses
         − Festering (nature magic)
```

### 2. Rest: press **End Turn** while you still have AP left

```
immediately:            −10% of Max Fatigue
at start of next turn:  25% of Max Fatigue × (1 + max(0, Willpower − 40) / 200)
                        (this REPLACES the Fatigue Recovery stat, then the same bonuses as above are added)
plus +15 Initiative for that next turn's timing, so a rested unit acts sooner
```

- **AP left over doesn't matter.** Ending with 1 AP or 3 AP rests the same, and you can rest after moving or attacking. The only thing that doesn't count is a turn that ended because AP ran out.
- **Willpower only boosts resting.** Each point above 40 adds 0.5% to the rest amount: Willpower 60 gives ×1.10, Willpower 80 gives ×1.20.
- Your normal Fatigue Recovery stat does **nothing** on a rested turn. The 25% replaces it.

### 3. Defend (2 AP, ends your turn)

```
immediately: −10 fatigue (flat)
defence bonus until your next turn, for Melee DEF and Ranged DEF separately:
    bonus = clamp(5 + current DEF ÷ 10, 5, 15)
next turn: normal recovery (Defend is not a rest)
```

### Worked example

Max Fatigue 60, Fatigue Recovery 5, Willpower 50, no bonuses:

| What you did | Recovered |
|---|---|
| Used all AP | 5 (next turn) |
| **Ended turn with AP left (rest)** | 6 now + 15 next turn (60 × 0.25 × 1.05 = 15.75, rounded down) = **21** |
| Defend | 10 now + 5 next turn = **15**, plus +5 to +15 defence |

**Takeaway:** resting is by far the best way to recover, and it scales with Max Fatigue. If you have AP you can't use well, end the turn instead of spending it. Defend is worth it when the defence matters more than recovery.

## Stages and penalties

Stages are measured against Max Fatigue. Each stage **multiplies** the stats listed:

| Stage | From | Initiative | Melee ATK | Ranged ATK | Melee DEF | Ranged DEF | Dodge |
|---|---|---|---|---|---|---|---|
| Fresh | 0% | — | — | — | — | — | — |
| Winded | 30% | ×0.95 | — | — | — | — | — |
| Tired | 50% | ×0.90 | ×0.95 | ×0.95 | ×0.95 | — | ×0.95 |
| Fatigued | 70% | ×0.80 | ×0.88 | ×0.85 | ×0.88 | ×0.90 | ×0.85 |
| Exhausted | 90% | ×0.75 | ×0.75 | ×0.70 | ×0.75 | ×0.80 | ×0.70 |

On top of the stages:
- **Slower turns.** Every 10 fatigue adds 1 to the time before the unit's next turn (`fatigue ÷ 10`).
- **Weak swings when nearly empty.** If the fatigue left (Max − current) is less than an attack's cost, the attack's strength is scaled by `max(0.15, (fatigue left ÷ cost)^1.8)`. A swing with half the fatigue it needs lands at about 29% strength.

**Can't be exhausted:** [[Iron Endurance]] and Immunity. Some units ignore the fatigue limit entirely.

## Other recovery

| Source | Amount |
|---|---|
| Fatigue Restore (gnome), Prayer of Renewal | −16 on an ally (upgrades: 20, then 30) |
| Verdant Wind | −6 per round in radius 3 for 3 rounds (upgrade: 9) |
| Fatigue Drain / Sap Stamina | +15 to an enemy, −15 to yourself (upgrade drains 20) |
| Grand Finale | Clears all allies' fatigue |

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

Because resting returns a share of Max Fatigue, big pools like Half-Ogre and Minotaur get more from resting than their low recovery stat suggests. Backgrounds, traits and gear add to all of these.

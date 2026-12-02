---
type: guide
tags:
  - guide/mechanics
source: game code (modes/tactical/behavior_resolver.py, attack_resolver.py, enemy_ai.py, gui combat_screen.py)
---

Questions where two things look the same, or where it isn't obvious whether effects stack.

> [!info] Source
> Read from the game code of the current Early Access build. A patch can change it.

## How "behaviour" effects stack (the general rule)

Many traits grant a named behaviour with a value (for example `concussive_strike: 0.2`). When a unit has the same behaviour from several sources, the game uses **only the highest value**; same-name behaviours never add up. Effects tied to a weapon (like Mace Fighting's) only count while that weapon is wielded.

Designers make things stack by giving them a **different** behaviour name, as Concussive does below.

## Stun on heavy hits: Concussive Strike, Concussive, Mace Fighting

```
stun chance = highest concussive_strike source + highest concussive_strike_bonus source
roll once per melee hit that deals 12 or more damage (after armour)
```

| Source | Counts as | Chance |
|---|---|---|
| [[Concussive Strike]] ([[Armor Breaker]] trait) | base | 20%, 30% at level 2 |
| [[Mace Fighting]] level 5+ (mace only) | base | 15% |
| [[Bloodline of Giants]] (hidden depth) | base | 20% |
| [[Concussive]] (Mace Fighting trait) | **bonus** | +10%, +20% at level 2 |

**Maces also have a separate built-in stun:** **5%** on every melee hit with a mace, at any damage. It's an independent roll, made before the Concussive check.

**Worked example.** A mace user with Mace Fighting 5+, Concussive Strike 2 and Concussive 2, hitting for 12+:
- Concussive roll: `max(30%, 15%) + 20% = 50%`.
- Built-in mace roll: 5%.
- Total chance to stun: `1 − (0.95 × 0.50) =` **52.5%**.

**Is it worth taking both?**
- **Concussive Strike + Concussive:** yes, they add.
- **Concussive Strike + Mace Fighting level 5:** only the higher counts, so Concussive Strike's 30% replaces the mace's 15%. Taking Concussive Strike on a mace user upgrades 15% to 30%, but don't count on 45%.
- **Two base sources at once** (for example Bloodline of Giants plus Concussive Strike): no extra chance. Only the highest counts.

## Ghost Step vs Disengage

For your own units, both do **the same thing**: moving out of an enemy's reach **doesn't provoke disengagement attacks**. The game checks them side by side, together with the [[Street Urchin]] signature, the goblin racial free disengage and invisibility. Any one of them is enough.

| | [[Disengage (Skill Trait, Skirmisher)\|Disengage]] (uncommon) | [[Ghost Step (Skill Trait, Skirmisher)\|Ghost Step]] (rare) |
|---|---|---|
| No disengagement attacks when leaving melee | ✔ | ✔ |
| Upgrade | none | Level 2: −10% enemy ranged hit chance against you |

**Verdict:** never take both on the same unit; the second adds nothing. Ghost Step is Disengage plus a ranged-defence upgrade. Take whichever you're offered first. Disengage is easier to roll because it's uncommon.

**What zones of control actually do to your units:**
1. Every enemy you move away from gets a **free attack (disengagement attack)** unless one of the effects above applies.
2. Shooting while an enemy is **adjacent** gives **−20** to your ranged hit chance. Neither skill removes this.

Your units' movement isn't stopped by zones of control. "Stop on entering a zone of control" is a rule only the enemy AI follows.

## Related

[[Morale and Shaken]] · [[Fatigue]]

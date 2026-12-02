---
type: guide
tags:
  - guide/mechanics
source: game data (skills, skill traits, hidden-depth traits, relics)
---

Questions where two things look the same, or where it isn't obvious whether effects stack.

> [!info] Source and limits
> Built from the game's shipped data files. Where the answer depends on compiled code the wiki doesn't decompile, the page says so and gives the most likely reading of the data.

## Stun on heavy hits: Concussive Strike, Concussive, Mace Fighting

Every source below works on **melee hits that deal 12+ damage**.

| Source | Kind (data id) | Chance | Weapon |
|---|---|---|---|
| [[Concussive Strike]] ([[Armor Breaker]] trait) | base `concussive_strike` | 20% → 30% at level 2 | Any melee |
| [[Mace Fighting]] level 5+ | base `concussive_strike` | 15% | Maces only |
| [[Bloodline of Giants]] (hidden depth) | base `concussive_strike` | 20% | Melee |
| [[Concussive]] (Mace Fighting trait) | bonus `concussive_strike_bonus` | +10% → +20% at level 2 | "Added to any other stun chance" |

**How they combine:**
- **There's one stun roll per hit.** All sources feed the same check, so several sources never give extra rolls.
- **The bonus adds.** Concussive is a separate bonus effect whose text says it's added to the other stun chances.
- **The base sources most likely don't add to each other.** They're all the same effect, and the game gives a separate "bonus" effect for adding. So the highest base value probably wins. *The data doesn't settle this; the developer or a test mod can.*

**Worked example.** A mace user with Mace Fighting 5+, Concussive Strike 2 and Concussive 2:
`max(30%, 15%) + 20% = 50%` (most likely). That would be 65% if the base sources were summed.

**Is it worth taking both?**
- **Concussive Strike + Concussive:** yes. One is a base chance and the other a bonus, so they're designed to combine.
- **Concussive Strike on a mace user:** it upgrades the base from 15% to 30%, and it's the only way to get the stun on a non-mace melee weapon.

## Ghost Step vs Disengage

Both come in two versions, from the Dodge Master tree and from the [[Skirmisher (Skill)|Skirmisher]] tree.

| | [[Disengage (Skill Trait, Skirmisher)\|Disengage]] (uncommon) | [[Ghost Step (Skill Trait, Skirmisher)\|Ghost Step]] (rare) |
|---|---|---|
| Text | "Slip out of melee without provoking a free attack." | "Slip through enemy zones of control." |
| Solves | The **free attack** when you step away from an adjacent enemy | **Movement**: zones of control normally stop you; this lets you keep walking past enemies |
| Upgrade | None | Level 2: −10% enemy ranged hit chance against you |

**In short:** Disengage makes **leaving** a fight safe; Ghost Step lets you **move through** an enemy line. The data doesn't say whether Ghost Step also stops the free attack on leaving melee. If it does in play, Disengage adds little once you have Ghost Step.

Other ways to avoid the free attack: the [[Street Urchin]] signature (never takes a disengagement attack), a relic power ("never provokes disengagement attacks"), and a magic property that turns movement into a jump that ignores zones of control.

## Related

[[Morale and Shaken]] · [[Fatigue]]

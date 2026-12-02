---
type: guide
tags:
  - guide/mechanics
source: game code (modes/tactical/morale.py, status_applier.py, combat_constants/xp_morale.py, systems/family_bonds.py)
---

How morale works: when a unit has to check, how the roll works, what Shaken does, and how to stop it.

> [!info] Source
> Read from the game code of the current Early Access build (`modes/tactical/morale.py` and related modules). The numbers are the game's own constants, so a patch can change them.

## The roll

```
pass if  d100 ≤ effective Willpower
```

So **Willpower is your pass chance in percent**. A unit with 45 Willpower passes 45% of the time. At 100 or more it always passes.

```mermaid
flowchart TD
    T[Trigger] --> I{Immune?<br/>War Veteran, Cold-Blooded,<br/>Oath Unbroken relic...}
    I -- yes --> X[No check]
    I -- no --> R{"d100 ≤ effective Willpower?"}
    R -- pass --> P[Nothing happens<br/>+ Steadfast XP]
    R -- fail --> S{Already Shaken?}
    S -- no --> SH["Shaken: −20 Willpower<br/>for 5 of its own turns"]
    S -- "yes, enemy" --> FL[Flees the field]
    S -- "yes, your merc" --> N[Nothing more:<br/>your mercs never flee]
```

## What triggers a check

| Trigger | Rule | Willpower modifier |
|---|---|---|
| **An adjacent ally dies** | The ally was next to you | — |
| **A family member dies** | Siblings or father and son, anywhere on the field | **−15** |
| **Low HP** | Your HP drops below **25%** of max | — |
| **Outnumbered** | Adjacent enemies ≥ **3 × (adjacent allies + 1)**. Alone: 3 enemies next to you. With one ally beside you: 6. | — |
| Ability and passive triggers | Warcry of Ruin (−30), Terrifying (−15 the first time you engage it in melee), [[Rattling Shots]], Crumbling Resolve | as listed |

Traits that ignore ally deaths ("has buried too many to be shaken by one more") skip the adjacent-ally check.

## Effective Willpower in a check

```
effective Willpower = Willpower stat (with every buff and debuff, Shaken's −20 included)
                    + trigger modifier            (kin death −15, Warcry −30, …)
                    + 30   if the unit has Fearless
                    + 20   if the unit has Last Stand and is below 25% HP
                    − 5    if any adjacent enemy has Intimidating Presence (one counts, not each)
                    + 5    if any adjacent ally has Rallying Presence (one counts)
                    + Willpower behaviour bonuses, ally willpower auras (songs), dark chant
                    + relationship "anchor" bonus from close comrades standing next to you (your mercs only)
                    − encirclement penalty when surrounded
```

## Shaken

- **−20 Willpower** for **5 of the unit's own turns**. Being Shaken makes the next check easier to fail.
- An **enemy** that fails a check while already Shaken **flees**. Your mercenaries never flee: a second failure does nothing more.
- Some abilities make a unit Shaken without any roll: Rout, Dissonant Chord, Grand Finale, Ragnarok and Executioner's Tithe.
- Status immunity blocks Shaken entirely: [[Unbreakable Will (Skill Trait)]], the Iron Will and Steady magic properties, Immunity, Avatar State and Battle Trance.

## Never checks

[[War Veteran]] (and its upgrade), the enemy passive Cold-Blooded, the Oath Unbroken relic power, some feral beasts, and a cornered animal that has its bonus.

## Cures and boosts

| Effect | Where |
|---|---|
| Cleanse Shaken on all allies, +25 Willpower for 2 turns | Rallying Cry |
| Cleanse Shaken on all allies, +20 Willpower for 3 turns | Anthem of Valor |
| Cleanse Shaken within 3 hexes | Cleansing Wave |
| Raise nearby Willpower | [[Rally (Ability)]], Song of Valor (+8), Mocking Anthem (+6) |

**Willpower also matters outside morale.** Each point above 40 raises fatigue recovery when resting (see [[Fatigue]]) and adds Magic Power.

## Punishing Shaken foes

- [[Mind Shaper]] signature: **+12** to hit a Shaken foe.
- One trait: **+14%** damage against a Shaken foe.
- A cultist trait: **+19%** damage while *you* are Shaken.
- Each enemy you make Shaken counts toward your merc's "enemies routed" record.

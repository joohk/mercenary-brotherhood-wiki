---
type: guide
tags:
  - guide/mechanics
source: game data (glossary.json, stats.json, abilities, traits, enemy passives)
---

How morale works: what forces a morale check, what Shaken does, and how to prevent or cure it.

> [!info] Source and limits
> Built from the game's shipped data files (`modding/reference_data/`). The data gives the **inputs**: Willpower, check modifiers and what causes a check. The **exact roll formula** (how Willpower turns into a pass chance) is in the compiled game code, which this wiki doesn't decompile. Anything not stated in the data is marked *unknown*.

## The short version

```mermaid
flowchart TD
    T[Trigger: ally dies nearby, a fear ability,<br/>Terrifying foe, Suppression hit...] --> C{Morale check<br/>vs Willpower<br/>+ check modifiers}
    C -- pass --> OK[No effect<br/>Steadfast skill gains XP]
    C -- fail --> S[Shaken: −20 Willpower]
    S -- "fails again (enemies only)" --> F[Fleeing]
    S -- "Rally / Anthem / Cleansing Wave" --> OK2[Shaken removed]
```

- **Shaken = −20 Willpower.** That's the only stat effect the data names. A lower Willpower then makes the next morale check easier to fail.
- **Your mercenaries never flee.** Enemies do: an enemy that is already Shaken and fails again **Flees** (Warcry of Ruin says so explicitly: "Shaken (or Fleeing if already Shaken)").
- **Willpower** is the stat the check is made against. Willpower above 40 also boosts fatigue recovery, Magic Power and [[Second Wind (Ability)|Second Wind]] healing.

## What forces a morale check

| Trigger | Modifier | Source |
|---|---|---|
| An ally dies alongside you | — | Implied by traits that skip it ("Never makes a morale check when an ally dies alongside them") |
| Each deserter ally that dies within 3 hexes | −8 Willpower **permanently**, plus an immediate check | Crumbling Resolve (enemy passive) |
| First time you engage a [[Terrifying]] foe in melee | Check at **−15** Willpower | Terrifying (enemy passive) |
| Warcry of Ruin, enemies within 6 hexes | Check at **−30** Willpower | Warcry of Ruin |
| A hit on a foe at 4+ Suppression | Forced check | [[Rattling Shots]] |

**Modifiers applied only to the check:**
- Adjacent ally with Rallying Presence or Iron Discipline: **+5**.
- Adjacent enemy with Intimidating Presence: **−5**.
- Iron Discipline: allies within 3 hexes of a dying carrier get **−10** Willpower for 2 turns.

## What makes a unit Shaken directly (no check)

Rout, Dissonant Chord (also −12 Willpower for 2 turns, radius 2), Grand Finale (every enemy), Ragnarok, and Executioner's Tithe (foes within 2 hexes of your kill).

## Protection and cures

| Effect | Where |
|---|---|
| Automatically pass all morale checks | [[War Veteran]] |
| Immune to Shaken | [[Unbreakable Will (Skill Trait)]], Unbreakable Will (trait), Iron Will and Steady magic properties, Oathkeeper |
| You and allies within 3 tiles cannot be Shaken | a relic power |
| Immune to all statuses for a few turns | Immunity, Avatar State, Battle Trance |
| Cleanse Shaken from all allies + Willpower boost | Rallying Cry (+25 for 2 turns), Anthem of Valor (+20 for 3 turns) |
| Cleanse Shaken within 3 hexes | Cleansing Wave |
| Raise Willpower nearby | [[Rally (Ability)]], Song of Valor (+8), Mocking Anthem (+6) |

## Punishing Shaken foes

- [[Mind Shaper]] signature: **+12** to hit against a Shaken foe.
- A Shaken-target trait: **+14%** damage against a Shaken foe.
- A cultist trait: **+19%** damage while *you* are Shaken.

## Unknown from the data

- The pass chance per point of Willpower.
- How long Shaken lasts without a cure.
- Whether being reduced to low HP triggers a check.

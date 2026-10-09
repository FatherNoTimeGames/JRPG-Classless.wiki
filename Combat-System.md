# Combat System

## Combat Style

The game uses **speed-based timeline turn-based combat**.

Combat is not real-time.  
It does not use an ATB-style real-time gauge.  
Turn order is determined by Speed.

Current confirmed direction:

- Each character is limited to one turn per round by default.
- Speed determines who acts first.
- Extra turns are possible only if specifically granted by an ability, skill, buff, or item.
- Speed buffs, debuffs, and disables can affect turn order.
- The party contains four player characters.

## Timeline Model

Confirmed model:

### Dynamic Round Queue

Each round:

1. All eligible living combatants are collected.
2. They are sorted by Speed.
3. The queue is processed one combatant at a time.
4. Each combatant normally acts once.
5. If Speed changes during the round, combatants who have not acted yet may be reordered.
6. Combatants who already acted are not affected until the next round, unless an effect specifically grants an extra turn or alters their turn.
7. When all eligible combatants have acted or been skipped, the round ends.
8. A new round begins.

## Speed and Turn Order

Current direction:

- Agility determines Speed.
- Dexterity is used as the first tie fallback when Speed is equal.
- If Speed and Dexterity are still tied, player combatants act before enemy combatants.

## Revive and Enable Rules

Confirmed direction:

- If a character is revived or enabled mid-round, they wait until the next round to act.

This keeps the turn system simple and predictable.

## Extra Turns

Extra turns are exceptions to the normal rule.

Possible sources:

- Abilities.
- Buffs.
- Items.
- Boss mechanics.
- Status effects.

Open questions:

- Are extra turns inserted immediately?
- Do extra turns consume the character’s normal next round turn?
- Can multiple extra turns stack?
- Are extra turns visible on the timeline?

## Core Stats in Combat

Current stat responsibilities:

- **Strength:** physical damage base numbers.
- **Agility:** Speed and dodge chance.
- **Dexterity:** physical accuracy, physical crit, Speed tie fallback.
- **Vitality:** maximum HP.
- **Intellect:** magic damage scaling, magic damage crit, maximum mana pool.
- **Wisdom:** mana regeneration, magical accuracy, healing scaling.

## Weapon Scaling in Combat

Current direction:

Weapons use weighted stat scaling.

Default common split:

- 70% primary stat.
- 30% secondary stat.

Example:

- Sword: 70% Dexterity / 30% Strength.

Special weapons may override the default split.

## Accuracy and Dodge

Current direction:

- Agility provides dodge.
- Dexterity provides physical accuracy.

Open questions:

- Is dodge a percentage chance?
- Is physical accuracy a percentage chance?
- Does accuracy always oppose dodge?
- Can some attacks not be dodged?
- Does magic use magical accuracy against a separate defensive stat?
- Should dodge chance be visible to the player before committing to an attack?

## Player Turn Flow

On a player turn:

1. Display current combatant.
2. Display available commands.
3. Player chooses command.
4. If command requires target, enter target selection mode.
5. Player chooses target or targets.
6. Action executes.
7. UI and 3D presentation update.
8. Turn ends.
9. Timeline updates if needed.

Prototype commands:

- Attack.
- Defend.
- Wait.

Later possible commands:

- Skill.
- Item.
- Guard.
- Flee.

## Target Selection

Target selection must support:

- Controller focus navigation.
- Keyboard navigation.
- Touch tap selection.
- Clear visual focus state.
- Clear valid/invalid target state.

Confirmed prototype direction:

- Use UI buttons/portraits for targets first.
- Clickable/tappable 3D enemy models may be added later.
- Touch flow is tap enemy once to select, then tap Confirm to execute.

Open questions:

- Should multi-target skills use multiple selection steps?
- Should selected target show a floating marker, border, or both?
- Should invalid targets be hidden or grayed out?

## Enemy Turn Flow

On an enemy turn:

1. Enemy AI evaluates available skills.
2. Enemy selects target or targets.
3. Action executes.
4. Turn ends.
5. Timeline updates if needed.

Enemy AI should be data-driven and modular.

## Buffs, Debuffs, and Disables

Current disable direction:

- For the first implementation, disables cause the affected combatant to skip their current turn.

Future direction:

- Different disable types may behave differently.

Open questions:

- What happens if a combatant is disabled after already acting?
- Do disabled combatants remain visible in the timeline?
- How are disables displayed to the player?

Related pages:

- [[Core Stats & Scaling]]
- [[Progression System]]
- [[Game Loop & Encounter Structure]]
- [[Input & Platform Support]]
- [[Prototype Plan]]
- [[Architecture & Data Flow]]
# Open Questions

This page tracks unresolved design questions. Nothing on this page is final.

## Input Questions

- Should Android back button act as `ui_cancel`?
- Should touch use only direct taps, or also optional virtual buttons later?
- Should desktop mouse be treated as touch during prototype?
- What controller glyph style should be used?
- Should camera preset toggle be bound to a shoulder button or stick click?
- Should menu tabs use LB/RB, N/M, left/right navigation, or all of the above?

## Next/Previous Page Behavior

Current proposal:

- `battle_next_page` and `battle_prev_page` are UI tab/page navigation actions.
- In battle, they may switch command pages, target groups, or summary tabs.
- In safe room/hub, they may switch major menu tabs.
- In prototype, they may be reserved or used only for summary tabs.

Open question:

- Confirm this proposed behavior.

## Screen Orientation Questions

- Should the prototype UI be designed portrait-first?
- Should battle UI have separate portrait and landscape layouts?
- Should camera presets change based on orientation?
- How should timeline, party status, command menu, and target selection be arranged in portrait?

## Prototype Questions

- Target selection will use UI buttons first, with clickable 3D models later.
- Touch target flow is tap-to-select, then Confirm.
- Prototype commands are Attack, Defend, and Wait.
- What should Defend do in the prototype?
- What should Wait do in the prototype?
- Should battle log/message text be included in the prototype?

## Combat Questions

- Exact damage formula.
- Exact accuracy/dodge formula.
- Exact crit formula.
- Do enemies use the same stat system as players?
- How are extra turns inserted?
- Do extra turns consume the character’s next normal turn?
- How are disables displayed visually?

## Progression Questions

- Should passive-triggered abilities grant the +20% proficiency bonus?
- Should repeated actions have soft diminishing returns later if farming becomes a problem?
- Should discipline level-ups show a small combat notification, or only battle summary?
- What is the exact ability cost ramp?
- What is the exact discipline XP curve?

## Global Level Questions

- Exact global stat growth formula.
- Should stat growth preview be visible?
- Should global level-ups show immediate stat increases in battle summary?
- Should global XP scale with enemy tier?

## Mission Structure Questions

- Should safe room recovery always be full HP/MP/status?
- Should voluntary abandon always reset mission completely?
- Should voluntary abandon show a confirmation dialog?
- Should missions be selectable from hub with recommended difficulty?

## Hub Questions

- Does the hub fully heal the party?
- Is crafting hub-only?
- Is full gear shop hub-only?
- Are magic find upgrades permanent or per mission?
- Can the player reroll party in hub?

## Party Generation Questions

- Are rerolls unlimited?
- Do rerolls cost anything?
- How does stat allocation work?
- Can allocation reduce stats below generated values?
- Are generated characters visually distinct?

## Camera Questions

- What preset angles should exist first?
- Should boss battles have unique presets?
- When should free rotation become available?
- How should target selection work with preset cameras?

Related pages:

- [[Input & Platform Support]]
- [[Prototype Plan]]
- [[Combat System]]
- [[Progression System]]
- [[Game Loop & Encounter Structure]]
- [[Party Generation & Characters]]
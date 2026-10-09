# Input & Platform Support

## Target Input Philosophy

The game is designed **controller-first**, but must also support:

- Touch input on Android.
- Bluetooth keyboard input.
- Mouse input during desktop development.

All gameplay actions should be routed through **Godot InputMap actions**, not hard-coded keys or buttons.

## Screen Orientation

Current direction:

- Sensor-based rotation is allowed.
- The game must support portrait and landscape.
- Portrait is important because the developer prefers playing phone games in portrait.
- Battle UI and menu UI must be designed to reflow between orientations.

Design consequence:

- Portrait battle UI will likely need a vertical layout.
- Landscape battle UI can use a wider horizontal layout.
- Touch targets must remain large in both orientations.
- Timeline, command menu, party status, and target selection must remain readable in portrait.

## Core Input Rules

1. **No gameplay action may depend on hover.**  
   Hover states may exist as polish, but never as required interaction.

2. **All menus must be navigable by controller/keyboard focus.**  
   Godot `Control` nodes should use focus modes and neighbor focus paths.

3. **All touch interactions should be tap-based for the prototype.**  
   Drag gestures, swipes, and pinches are not required for the first version.

4. **Touch targets must be large enough for mobile.**  
   Buttons, target slots, and menu entries need generous hit areas.

5. **The same command must work across input types.**  
   Example: Confirm can be gamepad south button, keyboard Enter/Space, or touch tap.

6. **UI must not break when orientation changes.**  
   Battle and menu layouts should adapt to portrait and landscape.

## Expected Input Contexts

### Battle Command Menu

Used when a player character’s turn begins.

Actions:

- Navigate commands.
- Confirm command.
- Cancel/back.
- Possibly switch command pages or status panels.

### Target Selection

Used after selecting a command that requires a target.

Actions:

- Navigate valid targets.
- Confirm target.
- Cancel back to command.
- Touch tap to select target.
- Separate Confirm action to execute the command.

Current touch rule:

- Tap enemy once to select target.
- Tap Confirm to execute action.

### Battle Summary

Used after combat.

Actions:

- Confirm/continue.
- Possibly scroll or switch summary sections.
- Touch tap to continue or switch tabs.

### Safe Room / Hub Menus

Used outside combat.

Actions:

- Navigate menus.
- Switch tabs.
- Confirm.
- Cancel/back.
- Compare equipment.
- Spend skill points.

## Proposed Base InputMap Actions

This is the proposed starting set for the prototype.

| Action Name | Controller | Keyboard | Touch |
|---|---|---|---|
| `ui_accept` | Gamepad South | Enter / Space | Tap button |
| `ui_cancel` | Gamepad East | Escape / Backspace | Tap cancel button / Android back |
| `ui_up` | D-Pad Up / Left Stick | Up / W | Direct tap |
| `ui_down` | D-Pad Down / Left Stick | Down / S | Direct tap |
| `ui_left` | D-Pad Left / Left Stick | Left / A | Direct tap |
| `ui_right` | D-Pad Right / Left Stick | Right / D | Direct tap |
| `battle_prev_page` | Left Shoulder | Q / PageUp / M | Tap left tab |
| `battle_next_page` | Right Shoulder | E / PageDown / N | Tap right tab |
| `pause_menu` | Start / Menu | Escape | Pause button |
| `camera_preset_toggle` | Right Stick Click or Select | C / Tab | Camera button |

## What Next/Previous Page Do?

`battle_next_page` and `battle_prev_page` are UI page/tab navigation actions.

They are not core movement actions. They are used when a UI screen has multiple pages, tabs, or grouped panels.

### In Battle

Possible uses:

- Switch command pages if the command list becomes too large.
- Switch target groups, such as Enemies and Allies, if a skill can target both.
- Switch battle info panels, such as Timeline, Status, or Log.
- Switch Battle Summary sections if the summary is tabbed.

### In Safe Room / Hub

Possible uses:

- Switch major menu tabs.
- Examples: Party, Equipment, Skills, Stash, Shop, Crafting, Upgrades.

### In Prototype

For the first prototype, these actions can be reserved or lightly used.

Likely prototype uses:

- Switch Battle Summary sections if the summary has tabs.
- Switch target group if ally targeting is added.
- Otherwise remain disabled when there is only one page.

This prevents the actions from being hardcoded to one narrow purpose.

## Touch Input Direction

Current direction:

- Direct tap is the primary touch interaction.
- No virtual D-pad is required for the first prototype.
- Target selection uses tap-to-select, then Confirm.
- Menus use tappable buttons.
- Touch buttons should be large enough for comfortable phone use.

Open questions:

- Should Android back button act as `ui_cancel`?
- Should touch use optional virtual buttons later?
- Should desktop mouse be treated identically to touch during prototype testing?

## Godot Implementation Notes

For the prototype:

- Use Godot’s built-in InputMap.
- Use `Control` nodes for battle command and target selection UI.
- Use focus modes and focus neighbors for controller/keyboard navigation.
- Use touch-friendly buttons for Android.
- Avoid relying on raw key checks for gameplay actions.
- Keep battle input handling inside the battle scene rather than a global singleton for the first prototype.

Approved structure:

- Use a dedicated `BattleInputController` node inside the battle scene.

Related pages:

- [[Prototype Plan]]
- [[Combat System]]
- [[Architecture & Data Flow]]
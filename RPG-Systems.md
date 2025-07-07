# Generic RPG System

The Generic system provides basic functionality suitable for any RPG:

- Customizable base dice formula (e.g., `1d20`, `2d6`).
- Simple character sheets and notes.
- Flexible initiative management.

**Commands:**
- `/setup genericdice [base_dice]` (GM only)

# Fate RPG System

PlayByPostBot fully supports Fate Core/Condensed/Accelerated:

- Aspects, skills, stunts, stress, and consequences.
- Interactive aspect management (scene, game, zone aspects).
- Fate-specific dice rolling (`4df`).

**Commands:**
- `/fate scene aspects`
- `/fate extra create [extra_type] [name]`
- `/fate extra delete [extra_name]`
- `/fate extra view [extra_name]`
- `/fate extra list [extra_type]`

# Mongoose Traveller 2e RPG System

Traveller-specific features include:

- Skills and attributes management.
- Environmental conditions for scenes.
- Traveller-specific dice rolling and modifiers.
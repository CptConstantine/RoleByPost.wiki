# Character Management

PlayByPostBot provides robust character management features:

- Create, edit, and view player characters (PCs) and non-player characters (NPCs).
- Set active characters for easy dice rolling and narration.
- Import/export characters as JSON files for easy transfer.
- System-specific fields and validation (e.g., Fate aspects, Traveller skills).

**Commands:**
- `/character create pc [name] [owner]`
- `/character create npc [name] [owner]` (GM only)
- `/character sheet [char_name]`
- `/character list`
- `/character delete [char_name]`
- `/character transfer [char_name] [new_owner]` (GM only)
- `/character switch [char_name]`
- `/character setavatar [avatar_url] [char_name]`

# Scene Management

Scenes help organize your game into manageable encounters or locations:

- Create and manage multiple scenes.
- Track NPCs and notes within scenes.
- System-specific details (Fate aspects, Traveller environmental conditions).
- Pin scenes to channels for easy reference.

**Commands:**
- `/scene create [name]` (GM only)
- `/scene list` (GM only)
- `/scene switch [scene_name]` (GM only)
- `/scene rename [current_name] [new_name]` (GM only)
- `/scene delete [scene_name]` (GM only)
- `/scene view [scene_name]`
- `/scene addnpc [npc_name] [scene_name]` (GM only)
- `/scene removenpc [npc_name] [scene_name]` (GM only)
- `/scene pin` (GM only)
- `/scene off` (GM only)

# Dice Rolling

PlayByPostBot supports flexible dice rolling:

- Standard dice notation (`2d6+3`) and Fate/Fudge dice (`4df+1`).
- System-specific UI for modifying rolls with skills and attributes.
- GM-requested rolls with interactive buttons.

**Commands:**
- `/roll check [roll_parameters]`
- `/roll custom`
- `/roll request [chars_to_roll] [roll_parameters] [difficulty]` (GM only)

# Character Speech and Narration

PlayByPostBot provides immersive character speech and GM narration through special message prefixes.

## Character Speech

### Speaking as Your Active Character
```
pc::Your character's message here
```
- Uses your currently active character
- Displays character name and avatar
- Automatically formatted as character speech

### Speaking as a Specific Character
```
pc::Character Name::Message content
```
- Speak as any character you control
- Includes companions and controlled entities
- Must own or control the character

### Examples
```
pc::Hello everyone, I'm ready for adventure!
pc::Sir Reginald::I draw my sword and charge!
pc::Fluffy the Cat::*meows menacingly*
```

## NPC Speech (GM Only)

### Speaking as NPCs
```
npc::NPC Name::Message content
```
- Speak as any NPC
- Creates temporary NPC if doesn't exist
- Uses NPC avatar if available

### Using Aliases
```
npc::NPC Name::Alias::Message content
```
- Display custom name for this message
- Useful for disguises or alternate identities

### Examples
```
npc::Tavern Keeper::Welcome to the Prancing Pony!
npc::Mysterious Stranger::Hooded Figure::*whispers* Meet me at midnight...
```
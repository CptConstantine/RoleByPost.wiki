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

# Initiative Management

PlayByPostBot supports flexible initiative systems for managing turn order in combat or structured scenes.

## Initiative Types

### Generic Initiative
- **GM sets the order** manually
- Turns proceed in that order
- Start/End Turn buttons notify next participant

### Popcorn Initiative
- **Each participant picks who goes next**
- At the end of a round, the last person can pick anyone (including themselves)
- Promotes dynamic, narrative-focused combat

## Commands

### Starting Initiative
```
/initiative start [type] [scene]
```
- `type` - `generic` or `popcorn` (uses server default if not specified)
- `scene` - Optional scene name (uses active scene if not specified)

### Managing Participants
```
/initiative add [name]
/initiative remove [name]
```
- Add/remove PCs and NPCs from initiative
- Names autocomplete from available characters

### Ending Initiative
```
/initiative end
```
- Ends initiative in the current channel
- Clears all turn order data

### Configuration
```
/initiative default [type]
```
- Sets the default initiative type for the server
- GM only command

## Initiative Interface

The initiative tracker displays:
- **Current participant** (highlighted)
- **Turn order** (for Generic) or **Last actor** (for Popcorn)
- **Round number**
- **Interactive buttons** for turn management

# Channel Management

PlayByPostBot's channel management system helps organize your Discord server for optimal play-by-post gaming.

## Channel Types

### In-Character (IC)
- **Allows:** Character speech, narration, dice rolls
- **Restricts:** Administrative commands, setup commands

### Out-of-Character (OOC)
- **Allows:** All commands except narration

### GM Only
- Currently a placeholder. Set permissions manually in Discord

### Unrestricted
- **Allows:** All commands and narration

## Configuration Commands

### Set Channel Type
```
/setup channel type [channel] [channel_type]
```
- GM only command
- Choose from: `IC`, `OOC`, `GM Only`, `Unrestricted`

### View Channel Status
```
/setup channel status
```
- Shows all configured channels
- Displays current restrictions

# Reminders

PlayByPostBot provides comprehensive reminder systems to keep your play-by-post games active and engaging.

## Manual Reminders

### Send Reminder to User
```
/reminder send [user] [role] [message] [delay]
```
- **user/role** - Who to remind
- **message** - Custom reminder message
- **delay** - Time format: `24h`, `2d`, `90m`, or `60` (seconds)

### Set Personal Reminder
```
/reminder set [user] [time] [message]
```
- Set reminder for yourself or others (GM only)
- Custom message and timing
- Delivered via DM

### Examples
```
/reminder send @PlayerName "Don't forget to post your character's reaction!" 24h
/reminder send @Players "Session continues tomorrow" 12h
/reminder set @GM "Review encounter notes" 2d
```

## Automatic Reminders

### Configure Auto-Reminders
```
/reminder setauto [enabled] [delay]
```
- Automatically remind users when mentioned
- Only triggers if they haven't posted since mention
- Customizable delay period

### Check Status
```
/reminder autostatus
```
- View current auto-reminder settings
- See who's opted out
- Check delay settings

### User Opt-Out
```
/reminder autooptout [opt_out]
```
- Players can opt out of automatic reminders
- Set to `false` to opt back in
- Personal preference setting

## Time Format Options

### Supported Formats
- **Seconds:** `60`, `120`, `300`
- **Minutes:** `30m`, `45m`, `90m`
- **Hours:** `1h`, `6h`, `24h`
- **Days:** `1d`, `2d`, `7d`

### Examples
```
/reminder send @Player "Time to post!" 2h
/reminder send @Player "Weekly reminder" 7d
/reminder send @Player "Quick reminder" 300
```
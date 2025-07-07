# Commands Reference

Complete reference of all PlayByPostBot commands organized by category.

## Setup Commands

### System Configuration
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup system [system]` | Set RPG system for server | Admin |
| `/setup gmrole [role]` | Set GM role | Admin |
| `/setup playerrole [role]` | Set player role | Admin |
| `/setup status` | View server configuration | GM |

### Channel Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup channel type [channel] [type]` | Set channel type | GM |
| `/setup channel status` | View channel configurations | GM |

### Skills and Content
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup defaultskills [skills]` | Set default skills | GM |
| `/setup defaultskillsfile [file]` | Upload skills file | GM |

### AI Configuration
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup openai set_api_key [key]` | Set OpenAI API key | GM |
| `/setup openai status` | Check AI configuration | GM |

## Character Commands

### Character Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/character create pc [name] [owner]` | Create player character | Player |
| `/character create npc [name] [owner]` | Create NPC | GM |
| `/character sheet [name]` | View character sheet | Any |
| `/character list [options]` | List characters | Any |
| `/character delete [name]` | Delete character | Owner/GM |
| `/character switch [name]` | Set active character | Owner |
| `/character transfer [name] [user]` | Transfer character | GM |
| `/character setavatar [url] [name]` | Set character avatar | Owner |
| `/character narration` | Narration help | Any |

## Entity and Relationship Commands

### Entity Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/entity create [type] [name] [parent]` | Create entity | Owner/GM |
| `/entity list [options]` | List entities | Any |
| `/entity view [name]` | View entity details | Any |
| `/entity delete [name]` | Delete entity | Owner/GM |
| `/entity rename [name] [new_name]` | Rename entity | Owner/GM |

### Relationship Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/relationship create [from] [to] [type] [desc]` | Create relationship | Owner/GM |
| `/relationship remove [from] [to] [type]` | Remove relationship | Owner/GM |
| `/relationship list [entity]` | List relationships | Any |
| `/relationship transfer [entity] [new_owner]` | Transfer ownership | GM |

## Scene Commands

### Scene Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/scene create [name]` | Create scene | GM |
| `/scene list` | List scenes | GM |
| `/scene switch [name]` | Switch scene | GM |
| `/scene view [name]` | View scene | Any |
| `/scene delete [name]` | Delete scene | GM |
| `/scene rename [current] [new]` | Rename scene | GM |
| `/scene addnpc [npc] [scene]` | Add NPC to scene | GM |
| `/scene removenpc [npc] [scene]` | Remove NPC from scene | GM |
| `/scene clear` | Clear scene NPCs | GM |
| `/scene pin` | Pin scene to channel | GM |
| `/scene off` | Disable scene pinning | GM |

## Dice Rolling Commands

### Rolling

[params] AKA "roll parameters" is in the following format:
- modifier1 name:modifier1 value,modifier2 name:modifier2 value,...
- Entering 'skill' or 'attribute' as the modifier name and the skill or attribute name as the modifier value will tell the system to use the correct skill and/or attribute in the roll.
- Specific RPG systems expand on this to include other keywords, like 'boon' and 'bane' in Traveller.

| Command | Description | Permission |
|---------|-------------|------------|
| `/roll check [params]` | Roll dice for active character | Player |
| `/roll custom` | Open custom roll interface | Player |
| `/roll request [chars] [params] [diff]` | Request rolls from players | GM |

## Initiative Commands

### Initiative Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/initiative start [type] [scene]` | Start initiative | GM |
| `/initiative end` | End initiative | GM |
| `/initiative add [name]` | Add participant | GM |
| `/initiative remove [name]` | Remove participant | GM |
| `/initiative default [type]` | Set default type | GM |

## Reminder Commands

### Reminder Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/reminder send [user] [role] [msg] [delay]` | Send reminder | GM |
| `/reminder set [user] [time] [msg]` | Set personal reminder | GM |
| `/reminder setauto [enabled] [delay]` | Configure auto-reminders | GM |
| `/reminder autostatus` | Check auto-reminder status | Any |
| `/reminder autooptout [opt_out]` | Opt out of auto-reminders | Any |

## Rules and Recap Commands

### Story Recaps
| Command | Description | Permission |
|---------|-------------|------------|
| `/recap generate [days] [private]` | Generate story recap | Any |
| `/recap setauto [settings]` | Configure auto-recaps | GM |
| `/recap autostatus` | Check auto-recap status | Any |
| `/recap autonow` | Force auto-recap now | GM |

### Rules Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/rules question [prompt]` | Ask rules question | Any |
| `/rules homebrew [name] [text]` | Add homebrew rule | GM |
| `/rules homebrewlist` | List homebrew rules | Any |
| `/rules homebrewremove [name]` | Remove homebrew rule | GM |

## System-Specific Commands

### Traveller

Additional roll parameters for '/roll ...' commands
- 'Boon' or 'Bane' in the roll parameters will apply the correct logic.

### Fate System
| Command | Description | Permission |
|---------|-------------|------------|
| `/fate scene aspects` | View scene aspects | Any |
| `/fate extra create [type] [name]` | Create Fate extra | Owner |
| `/fate extra delete [name]` | Delete Fate extra | Owner |
| `/fate extra view [name]` | View Fate extra | Any |
| `/fate extra list [type] [relationships]` | List Fate extras | Any |

### Generic System
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup genericdice [dice]` | Set base dice formula | GM |

## Narration Prefixes

### Message Prefixes
| Prefix | Description | Permission |
|--------|-------------|------------|
| `pc::message` | Speak as active character | Owner |
| `pc::Name::message` | Speak as specific character/companion | Owner |
| `npc::Name::message` | Speak as NPC | GM |
| `npc::Name::Alias::message` | Speak as NPC with alias | GM |
| `gm::message` | GM narration | GM |

## Parameter Formats

### Time Formats
- Seconds: `60`, `120`, `300`
- Minutes: `30m`, `45m`, `90m`
- Hours: `1h`, `6h`, `24h`
- Days: `1d`, `2d`, `7d`

### Dice Formats
- Standard: `1d20`, `2d6+3`, `1d100`
- Fate: `4df`, `4df+2`, `4df-1`
- Custom: `3d8+5`, `2d10+1d6`

### Skill Formats
- Basic: `skill_name:value`
- List: `skill1:0, skill2:1, skill3:2`
- Specialization: `Gun Combat (Rifle):2`

### Channel Types
- **IC** - In-Character
- **OOC** - Out-of-Character
- **GM Only** - GM-restricted
- **Unrestricted** - All commands allowed
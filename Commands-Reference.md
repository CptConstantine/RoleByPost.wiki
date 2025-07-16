# Commands Reference

Complete reference of all PlayByPostBot commands organized by category.

## Setup Commands

### System Configuration
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup system [system]` | Set RPG system for server | Admin |
| `/setup gm-role [role]` | Set GM role | Admin |
| `/setup player-role [role]` | Set player role | Admin |
| `/setup status` | View server configuration | GM |

### Channel Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup channel type [channel] [type]` | Set channel type | GM |
| `/setup channel status` | View channel configurations | GM |

### Skills and Content
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup default-skills [skills]` | Set default skills | GM |
| `/setup default-skills-file [file]` | Upload skills file | GM |

### AI Configuration
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup openai set-api-key [key]` | Set OpenAI API key | GM |
| `/setup openai status` | Check AI configuration | GM |

## Character Commands

### Character Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/char create pc [name] [owner]` | Create player character | Player |
| `/char create npc [name] [owner]` | Create NPC | GM |
| `/char sheet [name]` | View character sheet | Any |
| `/char list [options]` | List characters | Any |
| `/char delete [name]` | Delete character | Owner/GM |
| `/char switch [name]` | Set active character | Owner |
| `/char transfer [name] [user]` | Transfer character | GM |
| `/char set-avatar [name] [url] [file]` | Set character avatar | Owner |

## Entity and Relationship Commands

### Entity Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/entity create [type] [name] [parent]` | Create entity | Owner/GM |
| `/entity list [options]` | List entities | Any |
| `/entity view [name]` | View entity details | Any |
| `/entity delete [name]` | Delete entity | Owner/GM |
| `/entity rename [name] [new_name]` | Rename entity | Owner/GM |
| `/entity access` [name] [access_level] | Change access level (Public or GM Only) | Owner/GM |

### Connections Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/link create [from] [to] [type] [desc]` | Create a link | Owner/GM |
| `/link remove [from] [to] [type]` | Remove a link | Owner/GM |
| `/link list [entity]` | List links | Any |
| `/link transfer [entity] [new_owner]` | Transfer ownership | GM |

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
| `/scene add-npc [npc] [scene]` | Add NPC to scene | GM |
| `/scene remove-npc [npc] [scene]` | Remove NPC from scene | GM |
| `/scene clear` | Clear scene NPCs | GM |
| `/scene pin` | Pin scene to channel | GM |
| `/scene unpin` | Disable scene pinning | GM |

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
| `/init start [type] [scene]` | Start initiative | GM |
| `/init end` | End initiative | GM |
| `/init add-char [name]` | Add participant | GM |
| `/init remove-char [name]` | Remove participant | GM |
| `/init set-default [type]` | Set default type | GM |

## Reminder Commands

### Reminder Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/reminder send [user] [role] [msg] [delay]` | Send reminder | GM |
| `/reminder set [user] [time] [msg]` | Set personal reminder | GM |
| `/reminder set-auto [enabled] [delay]` | Configure auto-reminders | GM |
| `/reminder auto-status` | Check auto-reminder status | Any |
| `/reminder auto-opt-out [opt_out]` | Opt out of auto-reminders | Any |

## Rules and Recap Commands

### Story Recaps
| Command | Description | Permission |
|---------|-------------|------------|
| `/recap generate [days] [private]` | Generate story recap | Any |
| `/recap set-auto [settings]` | Configure auto-recaps | GM |
| `/recap auto-status` | Check auto-recap status | Any |
| `/recap auto-now` | Force auto-recap now | GM |

### Rules Management
| Command | Description | Permission |
|---------|-------------|------------|
| `/rules question [prompt]` | Ask rules question | Any |
| `/rules homebrew [name] [text]` | Add homebrew rule | GM |
| `/rules homebrew-list` | List homebrew rules | Any |
| `/rules homebrew-remove [name]` | Remove homebrew rule | GM |

## System-Specific Commands

### Traveller

Additional roll parameters for '/roll ...' commands
- 'Boon' or 'Bane' in the roll parameters will apply the correct logic.

### Fate System
| Command | Description | Permission |
|---------|-------------|------------|
| `/fate scene aspects` | View scene aspects | Any |

### Generic System
| Command | Description | Permission |
|---------|-------------|------------|
| `/setup generic-dice [dice]` | Set base dice formula | GM |

## Narration
| Command | Description | Permission |
|---------|-------------|------------|
| `right-click -> Edit Narration` | Edit or delete a narrated message | Any |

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
# Basic Configuration

After installing PlayByPostBot, follow these steps to configure it for your server:

## 1. Set Up Roles

### GM Role
```
/setup gmrole [role]
```
- Designates who can use GM-only commands
- Must be a Discord Admin to set this

### Player Role
```
/setup playerrole [role]
```
- Designates who can create characters and participate
- Must be a Discord Admin to set this

## 2. Choose Your RPG System

```
/setup system [system]
```

**Available Systems:**
- `generic` - Basic system suitable for any RPG
- `fate` - Fate Core/Condensed/Accelerated
- `mgt2e` - Mongoose Traveller 2e

## 3. Configure Channels (Optional)

```
/setup channel type [channel] [channel_type]
```

**Channel Types:**
- `IC` - In-Character (allows narration, restricts admin commands)
- `OOC` - Out-of-Character (blocks narration, allows admin commands)
- `GM Only` - GM-only commands
- `Unrestricted` - All commands allowed

## 4. Set Up AI Features (Optional)

```
/setup openai set_api_key [api_key]
```
- Required for story recaps and rules questions
- Get an API key from OpenAI

## 5. Configure Default Skills (Optional)

If you are using a non-generic system like Fate or Traveller, you can customize the skills that new characters get.

```
/setup defaultskills [skill1:0, skill2:0, skill3:1]
```
or
```
/setup defaultskillsfile [.txt file]
```

## 6. Check Your Configuration

```
/setup status
```
Shows all current server settings and statistics.

## Next Steps

- Create your first character: `/character create pc [name]`
- Create a scene: `/scene create [name]`
- Start playing!

For detailed feature guides, see the [Features]# Basic Configuration

After installing PlayByPostBot, follow these steps to configure it for your server:

## 1. Set Up Roles

### GM Role
```
/setup gmrole [role]
```
- Designates who can use GM-only commands
- Must be a Discord Admin to set this

### Player Role
```
/setup playerrole [role]
```
- Designates who can create characters and participate
- Must be a Discord Admin to set this

## 2. Choose Your RPG System

```
/setup system [system]
```

**Available Systems:**
- `generic` - Basic system suitable for any RPG
- `fate` - Fate Core/Condensed/Accelerated
- `mgt2e` - Mongoose Traveller 2e

## 3. Configure Channels (Optional)

```
/setup channel type [channel] [channel_type]
```

**Channel Types:**
- `IC` - In-Character (allows narration, restricts admin commands)
- `OOC` - Out-of-Character (blocks narration, allows admin commands)
- `GM Only` - GM-only commands
- `Unrestricted` - All commands allowed

## 4. Set Up AI Features (Optional)

```
/setup openai set_api_key [api_key]
```
- Required for story recaps and rules questions
- Get an API key from OpenAI

## 5. Configure Default Skills (Optional)

```
/setup defaultskills [skill1:0, skill2:0, skill3:1]
```
or
```
/setup defaultskillsfile [.txt file]
```

## 6. Check Your Configuration

```
/setup status
```
Shows all current server settings and statistics.

## Next Steps

- Create your first character: `/character create pc [name]`
- Create a scene: `/scene create [name]`
- Start playing!

For detailed feature guides, see the [Features](../Features/Character-Management) section.
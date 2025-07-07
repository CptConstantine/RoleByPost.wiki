# Getting Started

Follow these quick steps to start using PlayByPostBot immediately:

1. **Invite the Bot**  
   Invite PlayByPostBot to your Discord server using the provided invite link. 

2. **Set Up Roles**  
   - `/setup gmrole [role]` to set the GM role.
   - `/setup playerrole [role]` to set the player role.

3. **Configure RPG System**  
   - `/setup system [system]` (e.g., `generic`, `fate`, `mgt2e`).

4. **Create Characters**  
   - `/character create pc [name] [owner]` for player characters.
   - `/character create npc [name] [owner]` for NPCs (GM only).

5. **Start Playing!**  
   See narration instructions for how to speak and narrate as your characters.

For detailed instructions, see [Installation](Installation) and [Basic Configuration](Basic-Configuration).

# Installation

## Adding PlayByPostBot to Your Server

### Step 1: Invite the Bot
Use this invitation link to add PlayByPostBot to your Discord server:

```
https://discord.com/oauth2/authorize?client_id=1379606934470135998&permissions=398291364880&scope=bot%20applications.commands
```

**Required Permissions:**
- Read Messages
- Send Messages
- Send Messages in Threads
- Embed Links
- Attach Files
- Read Message History
- Manage Messages
- Manage Webhooks
- Use Slash Commands
- Use Application Commands

### Step 2: Verify Installation
After inviting the bot, verify it's working by typing `/setup status` in any channel. You should see a response showing the bot's configuration status.

### Step 3: Basic Setup
See [Basic Configuration](Basic-Configuration) for next steps.
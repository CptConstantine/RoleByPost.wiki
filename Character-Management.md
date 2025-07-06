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
- `/character export [char_name]`
- `/character import [.json file]`
- `/character transfer [char_name] [new_owner]` (GM only)
- `/character switch [char_name]`
- `/character setavatar [avatar_url] [char_name]`
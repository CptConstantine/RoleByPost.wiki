## Contributing to Development

### Prerequisites
- Python 3.12.10 or higher, but not 3.13.*
- PostgreSQL database server
- Discord bot token

### Installation Steps

1. **Clone the repository**
   ```sh
   git clone https://github.com/CptConstantine/PlayByPostBot.git
   cd PlayByPostBot
   ```

2. **Set up virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**
   ```sh
   pip install -r requirements.txt
   ```

4. **Set up PostgreSQL database**
   - Install PostgreSQL locally or use a hosted service
   - Create a new database for the bot
   - Note your connection details

5. **Configure environment**
   Create a `.env` file:
   ```
   DISCORD_BOT_TOKEN=your-bot-token-here
   DATABASE_URL=postgresql://username:password@localhost:5432/your_database_name
   ENCRYPTION_KEY=your-encryption-key-here
   ```

6. **Run the bot**
   ```sh
   python main.py
   ```

### Resources
- [Discord.py Documentation](https://discordpy.readthedocs.io/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
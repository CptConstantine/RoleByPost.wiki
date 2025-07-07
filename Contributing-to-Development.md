## Contributing to Development

### Prerequisites
- Python 3.12.10 or higher
- PostgreSQL database server
- Discord bot token

### Installation Steps

1. **Clone the repository**
   ```sh
   git clone https://github.com/CptConstantine/PlayByPostBot.git
   cd PlayByPostBot
   ```

2. **Install dependencies**
   ```sh
   pip install -r requirements.txt
   ```

3. **Set up PostgreSQL database**
   - Install PostgreSQL locally or use a hosted service
   - Create a new database for the bot
   - Note your connection details

4. **Configure environment**
   Create a `.env` file:
   ```
   DISCORD_BOT_TOKEN=your-bot-token-here
   DATABASE_URL=postgresql://username:password@localhost:5432/your_database_name
   ENCRYPTION_KEY=your-encryption-key-here
   ```

5. **Run the bot**
   ```sh
   python main.py
   ```
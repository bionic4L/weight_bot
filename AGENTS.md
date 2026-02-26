# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **weight_bot** — a Telegram bot for tracking weight gain/loss. It is a single-process Python application using `pyTelegramBotAPI` (telebot), SQLite (file-based), and `python-dotenv`.

### Running the bot

```
source venv/bin/activate
python main.py
```

Requires `TELEGRAM_TOKEN` environment variable (from Telegram's @BotFather). The bot uses long-polling (`bot.polling()`) — no web server needed.

### Key caveats

- **Missing dependency**: `pytz` is imported in `main.py` but not listed in `requirements.txt`. The update script installs it separately.
- **No tests, linter, or build system** exist in this codebase. There are no automated test suites to run.
- **SQLite DB** (`mutibot_database.sql`) is auto-created on first `/start` command — no manual DB setup needed.
- **`.env` file**: The bot reads `TELEGRAM_TOKEN` from a `.env` file via `python-dotenv`. Create `.env` with `TELEGRAM_TOKEN=<your-token>` in the workspace root if the env var is not already set.
- The bot will crash at startup if `TELEGRAM_TOKEN` is missing or invalid — this is expected behavior (the code does `os.environ['TELEGRAM_TOKEN']`).

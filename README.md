# Ovozli Telegram bot

Telegram bot that translates text when needed and turns it into speech with
Edge TTS. The bot uses Python 3.10 or later and has no database.

## Requirements

- Python 3.10+
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- Internet access for Telegram, translation, and Edge TTS services

## Install and run

Clone the repository and enter its directory:

```bash
git clone https://github.com/davronumrzoqov/ovozli_bot.git
cd ovozli_bot
```

Create and activate a virtual environment, then install the dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On Windows PowerShell, use these activation commands instead:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Create the local environment file and set `BOT_TOKEN` to your own Telegram
token:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
notepad .env
```

Start the bot:

```bash
python main.py
```

Keep the process running while using the bot. Send `/start` in Telegram, choose
a voice, and then send text. Press `Ctrl+C` in the terminal to stop it.

## GitHub Actions

The workflow runs dependency installation and a Python syntax check. It does
not run a long-polling bot process on a temporary GitHub Actions runner.

## Token safety

Never commit `.env` or paste a bot token into source code or workflow files. A
token that has already been published should be revoked and replaced through
@BotFather; removing it from the latest file does not erase it from Git history.

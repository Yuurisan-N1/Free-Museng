<div align="center">

<img width="100%" alt="header" src="https://capsule-render.vercel.app/api?type=waving&height=210&text=Free%20Museng%20Bot&fontAlign=50&fontAlignY=36&fontSize=56&desc=Telegram%20Bot%20That%20Opens%20a%20Muse%20Account%20From%20Your%20Gmail&descAlign=50&descAlignY=58"/>

<img alt="typing" src="https://readme-typing-svg.demolab.com?font=Inter&size=18&duration=3000&pause=650&center=true&vCenter=true&width=900&lines=Telegram+Bot+%7C+Membership+Gate;Gmail+Login+%7C+Two+Code+Flow;Fair+Queue+%7C+Concurrent+Slots;Leaderboard+%7C+Owner+Notifications"/>

<p>
  <img alt="python" src="https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white"/>
  <img alt="platform" src="https://img.shields.io/badge/Platform-Telegram%20Bot-111111"/>
  <img alt="target" src="https://img.shields.io/badge/Target-Muse-111111"/>
  <img alt="author" src="https://img.shields.io/badge/by-Yuurisandesu-111111"/>
</p>

<p>
  <b>Free Museng Bot</b> is a Telegram bot that opens a Muse account from a Gmail inbox the user already owns.<br/>
  A person messages the bot, joins the required channels, sends one Gmail address, enters the two codes that arrive in that inbox, and the bot finishes the account on its own. Several accounts can be processed at the same time within a configurable slot limit, and a fair queue holds everyone else until a slot frees up.<br/>
  Built and distributed by <b>Yuurisandesu</b>.
</p>

</div>

---

## Table of Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Bot](#running-the-bot)
- [Using the Bot](#using-the-bot)
- [Features](#features)
- [File Structure](#file-structure)
- [Disclaimer](#disclaimer)

---

## Requirements

- Python 3.12 or later
- pip
- Git
- A Telegram bot token from [@BotFather](https://t.me/BotFather)

---

## Installation

### Install Python

**Windows:**

1. Download the installer from https://www.python.org/downloads/ and run it
2. On the first screen tick **Add python.exe to PATH**, then continue with the default options
3. Open Command Prompt and verify:

```cmd
python --version
```

**Linux (Ubuntu / Debian):**

```bash
sudo apt-get update
sudo apt-get install -y python3 python3-pip
python3 --version
```

**macOS:**

```bash
brew install python
python3 --version
```

> If you do not have Homebrew, install it first from https://brew.sh

---

### Clone and Install

**Clone the repository:**

```bash
git clone https://github.com/Yuurisan-N1/Free-Museng.git
cd Free-Museng
```

**Install dependencies:**

```bash
pip install curl_cffi python-dotenv yuurisan

```

---

## Configuration

Copy the example env file and fill in the values:

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `BOT_TOKEN` | Telegram bot token from BotFather |
| `CHANNEL_ID` | Numeric id of the channel users must join before using the bot |
| `CHANNEL_USERNAME` | Username of that channel, shown in the join button |
| `CHANNEL_LINK` | Invite link shown in the join button |
| `SESSION_TIMEOUT_SECONDS` | How long a user has to reply with a code before the step expires |
| `POLL_INTERVAL_SECONDS` | How often the bot checks for the arriving login code |

### Bot Settings (config.json)

`sleep_seconds` is read at startup and logged, it is reserved for future use and does not change the bot's behavior today.

---

## Running the Bot

**Linux / macOS:**

```bash
python bot.py
```

**Windows:**

```cmd
python bot.py
```

Press `Ctrl+C` once to stop the bot cleanly.

**Run in background with screen (Linux / macOS):**

```bash
screen -S museng
python bot.py
```

Detach with `Ctrl+A` then `D`. Reattach anytime:

```bash
screen -r museng
```

---

## Using the Bot

1. Open the bot in Telegram and press **Start**
2. Join the required channel if the bot asks for it, then press the check button
3. Press **Create account** and send one Gmail address in the chat
4. The bot requests a signup code; open the Gmail inbox and send the six digit code back to the bot
5. The bot finishes opening the account and reports whether it is ready right away, or whether the last screen is asking for an invite code
6. Repeat with a different Gmail address for another account

Only `@gmail.com` addresses are accepted. A Gmail address that has already joined the Muse waitlist, or that has ever been asked for a card verification or a checkpoint, cannot be fixed by this bot; those accounts stay gated no matter what. A fresh Gmail that never touched Muse before, or an old Gmail that genuinely never joined the waitlist and never hit those checks, is what goes through cleanly.

Only a limited number of accounts run at the same time; anyone past that limit waits in a queue and is served in the order they joined.

---

## Features

### Membership Gate
Before any button works, the bot checks that the user is a member of the configured channel. A user who has not joined is shown a join button and a check button instead of the main menu.

### Two Code Login Flow
Opening an account needs two separate codes sent to the same Gmail inbox: one for the signup step and one for the login step. The bot asks for each one as it comes, waits patiently for the reply, and expires the step automatically if nothing arrives in time.

### Fair Queue
When every available slot is busy, a new request takes the next open spot in a waiting line instead of being dropped, and is picked up automatically once a slot frees up.

### Concurrent Slots
A configurable number of accounts can be opened in parallel rather than one at a time, so the bot does not become a single file line for every user.

### Gmail Domain and Eligibility Check
Only a properly formed `@gmail.com` address is accepted. The welcome message explains in both English and Indonesian exactly which accounts can and cannot pass: a Gmail that already joined the Muse waitlist, or that has been asked for a card check or a checkpoint, is turned away because no automation can clear that flag.

### Owner Notifications
Every finished login is reported quietly to a private chat for the bot owner with the Gmail address, the Telegram user, and the time, without ever telling the end user that this report was sent.

### Success Leaderboard
Every successful account is counted against the Telegram user who opened it, excluding the bot owner's own account. A top ten table is posted automatically to a dedicated channel every four hours, showing each user's username or name, their Telegram id, and their running total.

### Dated History Log
Every login outcome, successful or not, is appended to a dated log file on disk, so a day's activity can be reviewed later without depending on the live chat history.

### Graceful Shutdown
Pressing `Ctrl+C` stops the polling loop and every in-progress session cleanly, clearing the terminal line before exiting.

---

## File Structure

```text
Free-Museng/
├── utils/
│   ├── __init__.py                      # Package marker
│   └── banner.py                        # Banner and terminal title via yuurisan
├── history/                             # Dated login outcome logs (auto-generated)
├── bot.py                               # Main bot: Telegram polling, login flow, queue, leaderboard
├── config.json                          # Reserved sleep duration setting
├── leaderboard.json                     # Per-user success counts (auto-generated)
├── .env.example                         # Environment variable template
├── .gitignore
├── requirements.txt                     # Python dependencies
├── LICENSE                              # License file
└── README.md                            # This file
```

---

## Disclaimer

This tool is built for educational and technical exploration purposes. Use it wisely and at your own responsibility.

---

<div align="center">
<img width="100%" alt="footer" src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer"/>
</div>
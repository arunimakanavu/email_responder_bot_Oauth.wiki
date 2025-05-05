
# AI Email Responder Bot Documentation

Welcome to the GitHub Wiki for the **AI Email Responder Bot** project. This documentation will help you understand the architecture, setup, configuration, and usage of the project in detail.

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Setup Guide](#setup-guide)
- [How It Works](#how-it-works)
- [Modules Breakdown](#modules-breakdown)
- [OAuth vs Non-OAuth Modes](#oauth-vs-non-oauth-modes)
- [Usage Instructions](#usage-instructions)
- [Environment Variables](#environment-variables)
- [Models Used](#models-used)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## Overview

The AI Email Responder Bot is an intelligent email automation system that:

- Reads unread emails from your Gmail inbox.
- Generates replies using transformer-based AI models.
- Lets you approve or edit replies before sending them.
- Sends replies via Gmail API (OAuth2) or SMTP.

---

## Project Structure

```
.
├── main.py                  # CLI application to read, generate, and reply to emails
├── email_reader.py         # IMAP-based email fetcher
├── email_sender.py         # Sends email using Gmail API
├── ai_responder.py         # Generates responses using Hugging Face transformers
├── oauth_responderbot.py   # Fully automated Gmail OAuth bot with FLAN-T5
├── requirements.txt        # Python dependencies
└── secrets/
    └── client_secret.json  # Google API OAuth credentials
```

---

## Setup Guide

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/email-responder-bot.git
cd email-responder-bot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
```

### 3. Install Required Packages

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```
EMAIL=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
IMAP_SERVER=imap.gmail.com
```

> Use an App Password if you have 2FA enabled in Gmail.

### 5. Set Up Google OAuth (for oauth_responderbot.py)

- Go to the [Google Cloud Console](https://console.cloud.google.com/)
- Create a project and enable Gmail API
- Download `client_secret.json` and save it under the `secrets/` folder

---

## How It Works

The project offers two modes:

### Non-OAuth (main.py)

- Logs in using IMAP with email/password
- Fetches unread emails from your inbox
- Generates replies using GPT-2
- Lets you approve/edit before sending
- Sends replies via SMTP (custom or manual)

### OAuth Mode (oauth_responderbot.py)

- Uses OAuth to authenticate with Gmail API
- Fetches unread emails using Google API
- Generates replies using FLAN-T5
- Sends replies directly via Gmail API
- Marks messages as read

---

## Modules Breakdown

### main.py

Orchestrates the entire pipeline:
- Fetch unread emails (`get_unread_emails()`)
- Generate reply (`generate_response()`)
- Prompt for user approval/edit
- Send or skip email reply

### email_reader.py

- Connects to Gmail via IMAP
- Authenticates using credentials from `.env`
- Parses unread messages using `pyzmail36`

### ai_responder.py

- Loads GPT-2 model via Hugging Face's `pipeline`
- Accepts a prompt and returns a generated reply

### email_sender.py

- Uses Gmail API to send MIMEText messages
- Requires OAuth2 credentials

### oauth_responderbot.py

- Combines Gmail API and FLAN-T5 model
- Fully automated workflow with prompt confirmation

---

## OAuth vs Non-OAuth Modes

| Feature                 | main.py             | oauth_responderbot.py       |
|------------------------|---------------------|------------------------------|
| Authentication         | IMAP + App Password | OAuth2 (secure)              |
| Email Retrieval        | IMAP                | Gmail API                    |
| AI Model               | GPT-2               | google/flan-t5-base          |
| Sending Replies        | Manual/SMTP         | Gmail API                    |
| Auto Mark as Read      | Yes                 | Yes                          |
| Requires Client Secret | No                  | Yes                          |

---

## Usage Instructions

### Run Manually with GPT-2

```bash
python main.py
```

### Run Automatically with Gmail OAuth and FLAN-T5

```bash
python oauth_responderbot.py
```

---

## Environment Variables

| Variable       | Description                   |
|----------------|-------------------------------|
| EMAIL          | Your Gmail address            |
| EMAIL_PASSWORD | App password for your account |
| IMAP_SERVER    | Gmail IMAP server (`imap.gmail.com`) |

---

## Models Used

- **GPT-2**: For quick response generation (main.py)
- **FLAN-T5**: More advanced and context-aware responses (oauth_responderbot.py)

To change models, edit the `pipeline` configuration in `ai_responder.py` or `oauth_responderbot.py`.

---

## Troubleshooting

- **Invalid Credentials**: Ensure `.env` variables are correct
- **IMAP Errors**: Enable IMAP in your Gmail settings
- **OAuth Failure**: Make sure the `client_secret.json` is valid and scoped for Gmail API
- **Transformers Slow**: Use distilled or smaller models for better performance

---

## Future Improvements

- Add GUI for easier review/editing
- Auto-schedule email responses using cron
- Store response history in a database
- Add language detection and translation

---

## License

This project is released under the MIT License.


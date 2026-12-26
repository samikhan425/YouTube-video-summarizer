# n8n YouTube Video Summarizer Bot

An automated Telegram bot built with **n8n** and **Google Gemini AI** that takes any YouTube video link and instantly replies with a clean, structured summary in Hinglish (Roman English).

## How It Works
1. **Telegram Trigger:** Listens for any YouTube video URL sent to the Telegram bot.
2. **Google Gemini (`Message a model`):** Uses Gemini 2.5 Flash to analyze the video and generate:
   - Main Topic (1 line)
   - 5 Key Takeaways (bullet points)
   - Who should watch this (1 line)
3. **Telegram (`Send a text message`):** Sends the formatted summary directly back to the user on Telegram (with HTML parse mode to prevent Markdown entity-parsing errors).

## Tools & Stack
- **Automation:** n8n Cloud
- **AI Model:** Google Gemini 2.5 Flash
- **Interface:** Telegram Bot API (@BotFather)

## Setup Instructions
1. Import the `.json` workflow file into your **n8n** workspace.
2. Create a new bot using **@BotFather** on Telegram and connect the API token to both the **Telegram Trigger** and **Send a text message** nodes.
3. Connect your **Google Gemini** credentials (or Gateway credits) in the **Message a model** node.
4. Ensure **Parse Mode** is set to `HTML` in the Telegram Send Message node.
5. Click **Publish / Active** to run the bot live.

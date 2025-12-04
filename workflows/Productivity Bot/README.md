# 🤖 Shi - Personal Telegram Productivity Bot

A personal productivity Telegram bot built with n8n that helps me stay organized through scheduled reminders, to-do list management, and daily check-ins.

![Workflow Diagram](telegram-diagram.png)

## 💡 About This Project

This is a personal productivity project that I built to help myself stay on track with daily tasks and reminders. Instead of relying on generic reminder apps, I wanted something more conversational and personalized that integrates directly into my daily Telegram usage.

**Shi** (the bot's name) acts as a friendly AI-powered assistant that sends scheduled notifications and responds to natural language commands for managing tasks and reminders.

## ✨ Features

- **📋 To-Do List Management** - Add, view, and remove tasks through natural conversation
- **⏰ Scheduled Reminders** - Receive automatic reminders at configured times
- **🌅 Daily Check-ins** - Morning overview of tasks and evening recaps
- **💧 Wellness Reminders** - Periodic hydration and break reminders (every 4 hours)
- **🧠 Conversational AI** - Powered by Google Gemini for natural language understanding
- **💬 Memory Buffer** - Maintains conversation context for better interactions
- **🕐 Timezone Support** - Configured for Asia/Manila (UTC+8)

## 🛠️ Tech Stack

| Component           | Technology               |
| ------------------- | ------------------------ |
| Automation Platform | n8n                      |
| AI Model            | Google Gemini 2.5 Pro    |
| Messaging           | Telegram Bot API         |
| Memory              | n8n Buffer Window Memory |

## 📱 Example Interactions

```
User: remind me to submit my thesis at 9PM
Shi: Got it! I'll remind you at 9 PM to submit your thesis 📄

User: what reminders do I have today?
Shi: Here's your schedule for today 🗓️
  • 8 AM — Take vitamins
  • 2 PM — Stretch break
  • 9 PM — Submit thesis

User: cancel my 2 PM reminder
Shi: All set! I've removed your 2 PM stretch reminder ✨
```

## ⚙️ Workflow Components

- **Telegram Trigger** - Listens for incoming messages
- **Schedule Triggers** - Automated reminders at set intervals
- **AI Agent** - Processes messages with personality and context
- **Google Gemini Chat Model** - Powers natural language understanding
- **Simple Memory** - Maintains conversation history per session
- **Telegram Send** - Delivers responses back to the user

## 📥 Setup Instructions

1. Import `Telegram Bot.json` into your n8n instance
2. Configure the following credentials:
   - **Telegram Bot API** - Create a bot via [@BotFather](https://t.me/botfather)
   - **Google Gemini API** - Get your API key from Google AI Studio
3. Update the `chatId` in the Telegram nodes with your Telegram user ID
4. Customize the schedule triggers for your preferred reminder times
5. Activate the workflow

## 🔧 Customization

- Modify the system prompt in the AI Agent node to change Shi's personality
- Adjust schedule trigger intervals for different reminder frequencies
- Update timezone settings in the Date & Time node for your location

## 📄 License

This project is part of my [n8n-automations](https://github.com/Banyel3/n8n-automations) repository, licensed under the MIT License.

---

_Built as a personal productivity tool_

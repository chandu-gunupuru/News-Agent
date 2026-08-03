# 🚀 AI & Space News Agent (n8n)

An automated AI-powered news agent built with **n8n** that fetches the latest **Artificial Intelligence** and **Space** news, intelligently selects the most important stories, summarizes them using **Google Gemini**, and emails a professional daily news digest.

---

# ✨ Features

- ⏰ Runs automatically every day
- 🤖 Fetches the latest AI news from Google News RSS
- 🚀 Fetches the latest Space news from RSS feeds
- 📰 Selects the Top 5 AI news articles
- 🛰️ Selects the Top 5 Space news articles
- 📊 Prioritizes breaking news and major announcements
- 🤖 Uses Google Gemini to generate concise summaries
- 🔥 Highlights the biggest AI trend of the day
- 🛰️ Highlights the biggest Space trend of the day
- ✨ Generates a clean HTML email
- 📧 Sends the report directly to Gmail

---

# 🏗 Workflow

```text
Schedule Trigger
        │
        ▼
 ┌───────────────┬────────────────┐
 │               │
 ▼               ▼
AI News RSS   Space News RSS
 │               │
 ▼               ▼
Limit (Top 5) Limit (Top 5)
 │               │
 └───────┬───────┘
         ▼
      Merge News
         │
         ▼
 Aggregate Articles
         │
         ▼
 Google Gemini AI
         │
         ▼
 Generate HTML Summary
         │
         ▼
 Send Gmail
```

---

# 🛠 Technologies Used

- n8n
- Google News RSS
- Space News RSS
- Google Gemini API
- Gmail API

---

# 🌍 News Sources

## 🤖 AI News

- Google AI
- OpenAI
- Anthropic
- Microsoft AI
- Meta AI
- xAI
- Hugging Face

## 🚀 Space News

- NASA
- ESA
- ISRO
- SpaceX
- Blue Origin
- Space.com

---

# 📋 Prerequisites

Before importing the workflow, configure:

- Google Gemini API Credential
- Gmail OAuth2 Credential
- n8n (latest version)

---

# ⚙️ Installation

## 1. Clone this repository

```bash
git clone https://github.com/your-username/ai-space-news-agent.git
```

## 2. Open n8n

Import:

```
AI Space News Agent.json
```

## 3. Configure your credentials

- Google Gemini API
- Gmail OAuth2

## 4. Configure your RSS feeds

- AI News RSS
- Space News RSS

## 5. Activate the workflow

The workflow will automatically run according to your schedule.

---

# 📧 Output

Every day you'll receive a professional HTML email containing:

## 📰 Top 5 AI News

Each article includes:

- Title
- Two-line summary
- Why the news matters
- Read Full Article link

---

## 🚀 Top 5 Space News

Each article includes:

- Title
- Two-line summary
- Why the news matters
- Read Full Article link

---

## 🔥 Biggest AI Trend

A short summary of the most significant AI trend of the day.

---

## 🛰️ Biggest Space Trend

A short summary of the most significant Space trend of the day.

---

# 📁 Repository Structure

```
.
├── AI Space News Agent.json
├── README.md
├── LICENSE
└── screenshots/
    ├── workflow.png
    ├── email-output.png
    └── gmail-output.png
```

---

# ⚙️ Customization

You can easily customize:

- RSS feeds
- Number of articles
- Email recipient
- Schedule
- AI prompt
- AI model
- HTML email template
- News categories

---

# 📰 Example Email

## 🤖 Today's Top 5 AI News

- AI article summaries
- Why each story matters
- Read Full Article links

🔥 Biggest AI Trend

---

## 🚀 Today's Top 5 Space News

- Space article summaries
- Why each story matters
- Read Full Article links

🛰️ Biggest Space Trend

---

# 💡 Future Improvements

- Cybersecurity News
- Programming News
- Robotics News
- Startup News
- Finance News
- Quantum Computing News
- Cryptocurrency News
- Telegram Notifications
- Slack Integration
- Discord Notifications
- Microsoft Teams Integration
- AI Voice News Briefing

---

# 🤝 Contributing

Pull requests and improvements are welcome.

If you find a bug or have an idea, feel free to open an issue.

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

# 📄 License

This project is licensed under the MIT License.

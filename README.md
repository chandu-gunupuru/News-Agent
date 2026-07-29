
# AI News Agent (n8n)

An automated AI-powered news agent built with **n8n** that fetches the latest Artificial Intelligence news, summarizes the top stories using **Google Gemini**, and emails a clean daily digest.

## Features

- ⏰ Runs automatically every day
- 📰 Fetches AI news from Google News RSS
- 📊 Selects the top 5 news articles
- 🤖 Uses Google Gemini to generate concise summaries
- ✨ Creates a clean HTML email
- 📧 Sends the report directly to Gmail

---

## Workflow

```text
Schedule Trigger
        │
        ▼
Google News RSS Feed
        │
        ▼
Limit (Top 5 Articles)
        │
        ▼
Aggregate Articles
        │
        ▼
Google Gemini
        │
        ▼
Generate HTML Summary
        │
        ▼
Send Gmail
```

---

## Technologies Used

- n8n
- Google News RSS
- Google Gemini API
- Gmail API

---

## Prerequisites

Before importing the workflow, configure:

- Google Gemini API Credential
- Gmail OAuth2 Credential
- n8n (latest version)

---

## Installation

1. Clone this repository

```bash
git clone https://github.com/your-username/ai-news-agent.git
```

2. Open n8n

3. Import

```
News Agent.json
```

4. Configure your credentials

- Google Gemini API
- Gmail OAuth2

5. Activate the workflow

---

## Output

Every day you'll receive an email containing:

- Top 5 AI News
- Two-line summary for each article
- Why the news matters
- Link to the original article
- Biggest AI Trend of the day

---

## Repository Structure

```
.
├── News Agent.json
├── README.md
└── LICENSE
```

---

## Customization

You can easily change:

- RSS feed
- Number of articles
- Email recipient
- Schedule
- AI prompt
- AI model

---

## Example Output

- 📰 Top 5 AI News
- Article summaries
- Why each story matters
- Daily AI trend
- Clickable article links

---

## Contributing

Pull requests and improvements are welcome.

If you find a bug or have an idea, feel free to open an issue.

---

## Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

## 📄 License

This project is licensed under the MIT License.

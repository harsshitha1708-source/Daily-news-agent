# 📰 Automated Daily News Briefing AI Agent

An AI-powered news automation system that collects news articles from RSS feeds, analyzes them using Google Gemini, removes duplicate stories, and generates a structured daily news briefing.

## 🚀 Project Overview

The Automated Daily News Briefing AI Agent is built using **n8n, RSS Feeds, and Google Gemini**.

The system automatically collects news articles from RSS feeds and processes them using an AI-powered workflow. Google Gemini analyzes the collected articles, identifies important stories, categorizes them, and generates concise summaries with explanations of why each story matters.

The goal is to make daily news consumption faster, easier, and more organized.

## 🎯 Key Features

- **Automated News Collection:** Fetches news articles from RSS feeds.
- **AI-Powered Analysis:** Uses Google Gemini to analyze news content.
- **Duplicate Detection:** Identifies and removes duplicate news stories.
- **Smart Categorization:** Organizes news into six categories:
  - Technology
  - Artificial Intelligence
  - India
  - World
  - Business
  - Science
- **News Summarization:** Generates 3–4 sentence summaries for important stories.
- **Importance Analysis:** Explains why each news story matters.
- **Source Tracking:** Includes original article titles and URLs.
- **Scheduled Automation:** Uses n8n Schedule Trigger to automate daily news collection.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n Cloud | Workflow automation |
| Google Gemini | AI-powered news analysis |
| RSS Feeds | News data collection |
| JSON | Data exchange and processing |
| JavaScript Expressions | Dynamic data handling |

## 🏗️ System Architecture

The project follows this automated workflow:

```text
Schedule Trigger
       |
       v
    RSS Read
       |
       v
     Aggregate
       |
       v
 Google Gemini
       |
       v
  Basic LLM Chain
       |
       v
 AI News Analysis
       |
       v
 Daily News Report
```

### Workflow Explanation

**1. Schedule Trigger**

Automatically initiates the workflow at a configured time.

**2. RSS Read**

Collects news articles from configured RSS feeds.

**3. Aggregate**

Combines multiple news items into a single collection for processing.

**4. Google Gemini**

Provides the language model used for intelligent news analysis and summarization.

**5. Basic LLM Chain**

Processes the collected articles using a structured prompt and generates the daily news briefing.

**6. Daily News Report**

Produces categorized news summaries, article links, and explanations of their significance.

## 📊 Expected Output

The generated daily briefing includes:

- Important news headlines.
- Categorized news stories.
- 3–4 sentence summaries.
- Why each story matters.
- Original article titles.
- Links to original sources.

## ⚙️ Setup and Configuration

### Prerequisites

- An n8n Cloud account.
- A Google AI Studio account.
- A Google Gemini API key.
- RSS feed URLs.

### Configuration Steps

1. Create a workflow in n8n.
2. Add a Schedule Trigger node.
3. Configure RSS Read nodes with your preferred news feeds.
4. Add an Aggregate node to combine collected articles.
5. Configure Google Gemini credentials.
6. Connect the Gemini Chat Model to Basic LLM Chain.
7. Add a structured prompt for news analysis.
8. Execute and test the workflow.
9. Configure the desired daily schedule.

**Note:** Keep API keys and credentials private. Never upload them to GitHub.

## 🔒 Reliability and Accuracy

The AI prompt is designed with the following rules:

- Analyze only the supplied articles.
- Do not generate imaginary news.
- Do not introduce unrelated information.
- Mention missing information when necessary.
- Preserve original article titles and URLs.
- Remove duplicate stories.

AI-generated summaries should always be checked against their original sources.

## 🔮 Future Enhancements

- Automated email delivery of daily news briefings.
- Support for multiple RSS news sources.
- Improved duplicate detection.
- Personalized news categories.
- Daily and weekly news archives.
- Web-based dashboard for reading news reports.
- Additional AI-powered insights and trend detection.

## 📌 Project Status

**Currently in development.**

The n8n workflow has been configured with RSS Read, Aggregate, and Google Gemini components. Testing and refinement of the AI data-processing stage are ongoing.

## 👩‍💻 Author

Developed as an AI automation project to explore workflow automation, Large Language Models (LLMs), and practical AI agent development.

---

*Built with n8n + Google Gemini + RSS Feeds.*

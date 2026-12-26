# AI Marketing Performance Agent

An AI-powered marketing performance solution built with **n8n, Google Sheets, and Google Gemini** to automate campaign KPI calculations, monitor marketing performance, and generate actionable insights.

## Overview

AI Marketing Performance Agent consists of two independent workflows connected to the same Google Sheets database:

- **AI Chatbot:** Allows users to ask marketing performance questions in natural language, analyze campaign results, identify performance trends, and receive AI-generated insights.
- **Interactive Marketing Dashboard:** Visualizes campaign performance through KPI cards, interactive charts, and filters for campaign, platform, and date.

## Key Features

### AI Chatbot
- Natural language interaction.
- Marketing campaign performance analysis.
- Automated KPI analysis using a dedicated calculation workflow.
- Campaign comparison and performance evaluation.
- AI-generated insights and recommendations.
- Answers based on the connected campaign data.

### Interactive Dashboard
- Overall marketing performance KPIs.
- Campaign-level performance monitoring.
- ROAS and revenue analysis.
- Advertising spend and platform comparison.
- Daily performance trends.
- Interactive campaign, platform, and date filters.
- Dashboard data refresh from Google Sheets.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Sheets | Marketing campaign data storage |
| Google Gemini | AI-powered analysis and responses |
| HTML, CSS, JavaScript | Interactive dashboard |
| Chart.js | Data visualization |
| Docker | Self-hosted n8n environment |

## System Architecture

![System Architecture](architecture/system-architecture.png)

Google Sheets provides the marketing campaign data. n8n retrieves and processes the data, while the KPI Calculator workflow calculates campaign performance metrics. Google Gemini powers the AI chatbot and uses the calculation workflow to answer numerical questions.

The solution provides two outputs: an AI chatbot and an interactive marketing dashboard.

## Screenshots

### Dashboard

![Dashboard Overview](screenshots/dashboard/01-dashboard-overview.png)

### Chatbot

![Marketing Performance Analysis](screenshots/chatbot/01-marketing-performance-analysis.png)

## Data Structure

The Google Sheets database contains a `Campaign_Data` sheet with sample marketing campaign records.

The dataset includes the following fields:

- Date
- Campaign
- Platform
- Objective
- Spend (SAR)
- Impressions
- Clicks
- Conversions
- Revenue (SAR)

The dataset contains illustrative sample data for demonstration purposes and does not represent actual advertising campaign results.

## KPI Calculation Logic

The KPI Calculator workflow aggregates campaign data and calculates the following marketing performance indicators:

| KPI | Calculation |
|---|---|
| CTR | (Clicks / Impressions) × 100 |
| CPC | Spend / Clicks |
| CPM | (Spend / Impressions) × 1,000 |
| Conversion Rate | (Conversions / Clicks) × 100 |
| CPA | Spend / Conversions |
| ROAS | Revenue / Spend |

KPI calculations are performed by the dedicated n8n workflow to ensure consistent numerical results across campaign analysis.

## Repository Structure

```text
ai-marketing-performance-agent/
├── README.md
├── workflows/
│   ├── marketing-kpi-calculator.json
│   └── marketing-interactive-dashboard.json
├── database/
│   └── marketing-campaign-data.xlsx
├── screenshots/
│   ├── dashboard/
│   └── chatbot/
├── architecture/
│   └── system-architecture.png
└── .gitignore
```

## Setup

1. Set up a self-hosted n8n instance.
2. Import the workflow JSON files into n8n.
3. Configure your own Google Sheets and Google Gemini credentials.
4. Connect the workflows to your own marketing campaign database.
5. Update the spreadsheet references in the workflows.
6. Activate the workflows and test the chatbot and dashboard.

**Note:** Credentials and personal connection details are not included in this repository. Configure your own credentials before running the workflows.

## Limitations

- This is a prototype developed for demonstration purposes.
- The solution uses illustrative sample marketing data.
- The dashboard retrieves updated data when refreshed; real-time push updates are not implemented.
- The dashboard is designed to run through a self-hosted n8n instance and is not publicly hosted.
- The dashboard uses Chart.js through a CDN and requires an internet connection to load the charts.

## Future Enhancements

- Automated marketing performance reports.
- Scheduled campaign performance summaries.
- Budget optimization recommendations.
- Advanced campaign comparison and trend analysis.
- Integration with additional marketing platforms.
- Automated report delivery through email.

## Author

Developed as a portfolio project exploring AI-powered business process automation, marketing analytics, and performance monitoring.

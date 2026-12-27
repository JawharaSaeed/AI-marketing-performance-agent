# AI Marketing Performance Agent

An AI-powered marketing analytics and automation solution built with **n8n, Google Sheets, and Google Gemini** to automate campaign performance analysis, monitor marketing KPIs, and generate actionable recommendations.

## Overview

The AI Marketing Performance Agent helps simplify marketing performance monitoring by combining workflow automation, AI-powered analysis, and interactive data visualization.

The solution consists of three main components:

- **Marketing KPI Calculator:** An automated workflow that retrieves campaign data and calculates key marketing performance indicators.
- **AI Marketing Assistant:** A conversational AI agent that analyzes campaign performance, compares results, identifies issues, and provides actionable recommendations.
- **Interactive Marketing Dashboard:** A visual interface for monitoring campaign KPIs, advertising spend, revenue, and performance trends.

## Key Features

### AI Marketing Assistant
- Natural language interaction.
- Overall marketing performance analysis.
- Campaign performance comparison.
- Identification of underperforming campaigns.
- AI-powered marketing recommendations.
- Data-driven budget optimization suggestions.

### Interactive Dashboard
- Overall performance KPI cards.
- Campaign ROAS comparison.
- Advertising spend by platform.
- Daily revenue and advertising spend trends.
- Daily conversion monitoring.
- Campaign, platform, and date filters.

### Automated KPI Calculation
Automatically calculates:

- Click-Through Rate (CTR)
- Cost Per Click (CPC)
- Cost Per Mille (CPM)
- Conversion Rate
- Cost Per Acquisition (CPA)
- Return on Ad Spend (ROAS)

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Sheets | Campaign data storage |
| Google Gemini | AI-powered marketing analysis |
| HTML, CSS, JavaScript | Interactive dashboard development |
| Chart.js | Data visualization |
| Docker | Self-hosted n8n environment |

## System Architecture

The solution uses Google Sheets as its campaign data source, while n8n manages data processing, KPI calculations, and workflow execution.

The processed data supports two main user-facing components: the AI Marketing Assistant and the Interactive Dashboard.

![System Architecture](architecture/system-architecture.png)

## Dashboard Preview

The dashboard provides an interactive overview of marketing campaign performance.

### 1. Dashboard Overview

![Dashboard Overview](screenshots/dashboard/01-dashboard-overview.webp)

### 2. Marketing KPIs

![Marketing KPIs](screenshots/dashboard/02-marketing-kpis.webp)

### 3. Campaign Performance

![Campaign Performance](screenshots/dashboard/03-campaign-performance.webp)

### 4. Daily Performance Trends

![Daily Performance Trends](screenshots/dashboard/04-daily-performance-trends.webp)

## AI Assistant Preview

The AI assistant analyzes campaign data, identifies performance issues, and provides practical recommendations.

### Marketing Performance Analysis & Recommendations

![AI Marketing Recommendations](screenshots/chatbot/01-marketing-recommendations.png)

## Data Structure

The Google Sheets database contains a `Campaign_Data` sheet with illustrative marketing campaign records.

The dataset includes:

| Field | Description |
|---|---|
| Date | Campaign reporting date |
| Campaign | Campaign name |
| Platform | Advertising platform |
| Objective | Campaign objective |
| Spend_SAR | Advertising spend |
| Impressions | Total impressions |
| Clicks | Total clicks |
| Conversions | Total conversions |
| Revenue_SAR | Generated revenue |

The demonstration dataset contains 35 sample records covering five marketing campaigns over seven days.

**Note:** All campaign data is synthetic and used for demonstration purposes only.

## KPI Calculation Logic

| KPI | Formula |
|---|---|
| CTR | (Clicks / Impressions) × 100 |
| CPC | Spend / Clicks |
| CPM | (Spend / Impressions) × 1,000 |
| Conversion Rate | (Conversions / Clicks) × 100 |
| CPA | Spend / Conversions |
| ROAS | Revenue / Spend |

The dedicated KPI Calculator workflow performs the calculations and provides consistent results for AI-powered campaign analysis.

## Repository Structure

```text
AI-Marketing-Performance-Agent/
│
├── README.md
├── workflows/
│   ├── marketing-kpi-calculator.json
│   └── marketing-interactive-dashboard.json
│
├── database/
│   └── marketing-campaign-data.xlsx
│
├── architecture/
│   └── system-architecture.png
│
├── screenshots/
│   ├── dashboard/
│   │   ├── 01-dashboard-overview.webp
│   │   ├── 02-marketing-kpis.webp
│   │   ├── 03-campaign-performance.webp
│   │   └── 04-daily-performance-trends.webp
│   │
│   └── chatbot/
│       └── 01-marketing-recommendations.png
│
└── .gitignore
```

## Setup & Configuration

1. Set up a self-hosted n8n instance using Docker.
2. Import the provided n8n workflow JSON files.
3. Configure Google Sheets credentials.
4. Configure Google Gemini credentials.
5. Connect the workflows to the campaign data source.
6. Update spreadsheet references and workflow connections.
7. Activate the workflows and test the AI assistant and dashboard.

**Important:** Credentials, API keys, and private connection details are not included in this repository. Users must configure their own credentials.

## Limitations

- Developed as a portfolio prototype.
- Uses synthetic marketing campaign data.
- Dashboard data is refreshed when the page is reloaded.
- The dashboard runs through a self-hosted n8n instance and is not publicly hosted.
- Chart.js is loaded through a CDN and requires an internet connection.

## Future Enhancements

- Integration with Google Ads, Meta Ads, and TikTok Ads APIs.
- Automated scheduled marketing reports.
- Advanced campaign performance forecasting.
- Automated budget optimization.
- Email delivery of performance summaries.
- Role-based access for business teams.

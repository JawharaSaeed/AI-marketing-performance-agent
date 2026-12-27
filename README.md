# AI Marketing Performance Agent

An AI-powered marketing analytics and automation solution built with **n8n, Google Sheets, and Google Gemini**. The project automates marketing KPI calculations, provides interactive campaign performance monitoring, and generates actionable recommendations through an AI assistant.

## Project Overview

Marketing teams need to monitor multiple campaigns, evaluate advertising performance, and identify opportunities to improve results.

The AI Marketing Performance Agent addresses this need by combining workflow automation, AI-powered analysis, and interactive data visualization in one solution.

The system consists of three main components:

- **Automated KPI Calculator:** Retrieves campaign data and calculates marketing performance metrics.
- **AI Marketing Assistant:** Analyzes campaign results, identifies performance issues, and provides recommendations using natural language.
- **Interactive Dashboard:** Visualizes marketing KPIs, campaign performance, advertising spend, revenue, and daily trends.

## System Architecture

![System Architecture](system-architecture.png)

The system uses Google Sheets as the campaign data source. n8n processes the data, calculates KPIs, and supports both the AI assistant and the interactive dashboard.

## Key Features

### AI Marketing Assistant
- Natural language interaction.
- Marketing campaign performance analysis.
- Identification of underperforming campaigns.
- Comparison of campaign results.
- Actionable marketing recommendations.
- Data-driven budget optimization suggestions.

### Interactive Dashboard
- Overall marketing performance overview.
- KPI monitoring.
- Campaign ROAS comparison.
- Advertising spend by platform.
- Daily revenue and advertising spend trends.
- Daily conversion monitoring.
- Campaign, platform, and date filters.

### Automated KPI Calculation

The KPI Calculator workflow automatically calculates:

- **CTR:** Click-Through Rate
- **CPC:** Cost Per Click
- **CPM:** Cost Per Mille
- **Conversion Rate**
- **CPA:** Cost Per Acquisition
- **ROAS:** Return on Ad Spend

## Dashboard Preview

### 1. Dashboard Overview

![Dashboard Overview](<01-dashboard-overview.webp>)

### 2. Marketing KPIs

![Marketing KPIs](02-marketing-kpis.png)

### 3. Campaign Performance

![Campaign Performance](03-campaign-performance.png)

### 4. Daily Performance Trends

![Daily Performance Trends](04-daily-performance-trends.png)

## Sample Results & Insights

The solution was tested using 35 sample records across five marketing campaigns over seven days.

### Overall Marketing Performance

| KPI | Result |
|---|---:|
| Total Revenue | SAR 54,845.97 |
| Total Ad Spend | SAR 8,662.15 |
| Overall ROAS | 6.33x |
| Total Conversions | 1,200 |
| Average CTR | 6.45% |
| Average CPC | SAR 0.34 |
| Average CPA | SAR 7.22 |
| Conversion Rate | 4.65% |

### Key Findings

- **Best-performing campaign:** Retargeting achieved the highest ROAS at 11.80x and the lowest CPA at SAR 4.28.
- **Traffic opportunity:** Website Traffic achieved the highest CTR at 9.05%, but its conversion rate was only 2.86%.
- **Optimization opportunity:** Brand Video recorded the lowest ROAS at 2.36x and the highest CPA at SAR 13.49.

### AI-Generated Recommendations

Based on these findings, the AI assistant suggested:

1. Reviewing budget allocation toward high-performing campaigns.
2. Optimizing the Website Traffic landing page to improve conversions.
3. Refining audience targeting for awareness campaigns to reduce acquisition costs.

*Note: All results are calculated from synthetic demonstration data and are not actual business performance results.*

## AI Assistant Preview

The AI assistant goes beyond displaying metrics by identifying campaign issues and suggesting practical improvements based on the available performance data.

### Marketing Recommendations

![Marketing Recommendations](marketing-recommendations.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Sheets | Campaign data source |
| Google Gemini | AI-powered analysis and recommendations |
| HTML | Dashboard structure |
| CSS | Dashboard styling |
| JavaScript | Data processing and interactivity |
| Chart.js | Data visualization |
| Docker | Self-hosted n8n environment |

## Dataset

The project uses a sample Google Sheets dataset containing 35 records across five marketing campaigns over seven days.

The dataset includes:

- Date
- Campaign
- Platform
- Objective
- Advertising Spend (SAR)
- Impressions
- Clicks
- Conversions
- Revenue (SAR)

**Note:** The dataset is synthetic and intended for demonstration purposes. It does not represent actual business campaign results.

## KPI Calculation Formulas

| Metric | Formula |
|---|---|
| CTR | (Clicks / Impressions) × 100 |
| CPC | Spend / Clicks |
| CPM | (Spend / Impressions) × 1,000 |
| Conversion Rate | (Conversions / Clicks) × 100 |
| CPA | Spend / Conversions |
| ROAS | Revenue / Spend |

## Workflow

1. Campaign data is stored in Google Sheets.
2. n8n retrieves and processes campaign records.
3. The KPI Calculator aggregates campaign data and calculates performance metrics.
4. The AI assistant uses the KPI Calculator to answer analytical questions and generate recommendations.
5. The interactive dashboard displays campaign performance and visual insights.

## Setup & Configuration

1. Set up a self-hosted n8n instance using Docker.
2. Import the n8n workflow files.
3. Configure Google Sheets credentials.
4. Configure Google Gemini credentials.
5. Connect the workflows to the campaign data source.
6. Update spreadsheet references and workflow connections.
7. Activate the workflows and test the dashboard and AI assistant.

**Security:** Credentials, API keys, and private connection details should be configured locally and must not be committed to the repository.

## Limitations

- This project is a portfolio prototype.
- Uses synthetic campaign data.
- Dashboard data is refreshed when the page is reloaded.
- The dashboard requires a running n8n instance.
- Chart.js is loaded through a CDN and requires an internet connection.

## Future Improvements

- Integration with Google Ads, Meta Ads, and TikTok Ads APIs.
- Automated scheduled marketing reports.
- Campaign performance forecasting.
- Advanced budget optimization.
- Automated email reporting.
- Role-based access for business teams.

## Author

Developed as a portfolio project focused on AI-powered business automation, marketing analytics, and data-driven decision support.

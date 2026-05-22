# AI Market Intelligence & Competitor Tracking Workflow

A fully automated market monitoring system built with n8n that continuously tracks technology news, competitor activity, AI trends, funding announcements, and automation industry signals from multiple sources.

The workflow collects articles from RSS feeds, applies weighted keyword scoring, removes duplicates, generates AI-powered strategic analysis, and delivers executive briefings directly to Telegram.

Designed for founders, automation agencies, sales teams, and operators who need real-time competitive intelligence without manual research.

---

# Overview

The workflow runs automatically every 12 hours and performs a complete market analysis pipeline.

It gathers articles from multiple technology news sources, filters them using weighted NLP-style scoring, detects competitor mentions, and generates a structured AI briefing with trends, opportunities, and risk analysis.

The entire execution completes in a few seconds without manual work.

---

# Main Features

- Automated RSS monitoring
- Multi-source news aggregation
- Weighted keyword intelligence scoring
- Competitor tracking
- AI-powered trend analysis
- Duplicate article removal
- Strategic opportunity detection
- Executive Telegram briefings
- Urgent competitor alerts
- Analytics generation
- Cross-source aggregation
- Fully automated scheduling

---

# Workflow Architecture

```text
Schedule Trigger
        ↓
Configuration Engine
        ↓
RSS Feed Collection
        ↓
Keyword Intelligence Scoring
        ↓
Analytics & Deduplication
        ↓
AI Strategic Analysis
        ↓
Executive Brief Generation
        ↓
Telegram Delivery
        ↓
Competitor Alert Detection
        ↓
Execution Logging
```

---

# RSS Sources

The workflow pulls articles from multiple technology and startup news feeds.

Current sources include:

- HackerNews
- TechCrunch
- The Verge

Additional feeds can easily be added.

---

# Keyword Intelligence Engine

The system uses a weighted scoring model instead of simple keyword matching.

Each article is evaluated using multiple keyword groups with different importance levels.

---

# Keyword Groups

| Category | Examples | Weight |
|----------|----------|--------|
| Competitors | Zapier, Make, n8n, Workato | 3.0x |
| Core Automation Tech | workflow automation, iPaaS | 2.5x |
| AI Trends | AI agent, LLM, LangChain | 2.0x |
| Market Signals | no-code, low-code, APIs | 1.5x |
| Funding Activity | acquisition, funding, Series A | 1.8x |

---

# Scoring Logic

The relevance score is calculated using several weighted multipliers.

### Title Match

Keywords detected in article titles receive higher scoring because titles usually indicate the main topic.

```text
Title Match = 3 points
```

---

### Body Match

Keywords found inside article content receive lower weighting.

```text
Body Match = 1 point
```

---

### Source Weighting

Each RSS source has its own trust and relevance multiplier.

Example:
- HackerNews → 1.5x
- TechCrunch → 1.2x

---

# Example Relevance Calculation

```text
Competitor keyword in title
3 × 3.0 × 1.2 = 10.8

AI keyword in body
1 × 2.0 × 1.2 = 2.4
```

Articles below the minimum relevance threshold are automatically discarded.

---

# Duplicate Detection System

The workflow removes duplicate news stories appearing across multiple feeds.

The deduplication engine:

- Splits article titles into words
- Removes small/common words
- Calculates title overlap percentage
- Keeps only the highest-scoring version

This prevents repetitive news from appearing multiple times in reports.

---

# AI Strategic Analysis

After filtering and ranking articles, the workflow sends the final dataset to an LLM for strategic interpretation.

The AI analyzes:

- Emerging market trends
- Competitor movements
- Industry opportunities
- Risk indicators
- Overall threat level

---

# AI Output Structure

The generated briefing includes:

## Market Trends

Key developments and patterns detected across the news cycle.

---

## Competitive Activity

Highlights direct competitor mentions and strategic movements.

---

## Opportunities

Identifies areas for:
- automation services
- product positioning
- business expansion
- market differentiation

---

## Threat Assessment

AI-generated threat rating:
- LOW
- MEDIUM
- HIGH

with reasoning.

---

# Competitor Alert System

The workflow separately checks for direct competitor mentions.

If a competitor is detected:
- an urgent Telegram alert is triggered
- high-priority notification formatting is applied

This creates a second notification layer beyond the normal market briefing.

---

# Workflow Components

## Scheduling Engine

Runs automatically every 12 hours using cron scheduling.

---

## RSS Feed Reader

Fetches the latest articles from multiple sources.

---

## Scoring Engine

Applies:
- weighted keyword scoring
- relevance filtering
- source weighting

---

## Analytics Processor

Computes:
- keyword frequency
- source distribution
- competitor mentions
- article relevance ranking

---

## AI Analysis Layer

Generates strategic summaries and executive insights.

---

## Telegram Reporting

Sends:
- market briefings
- competitor alerts
- trend summaries

directly to Telegram.

---

# Technology Stack

- n8n
- RSS Feed Reader
- Telegram Bot API
- Groq API
- JavaScript
- HTTP Request Nodes
- AI Prompt Engineering
- Cron Scheduling
- Data Aggregation Logic
- Conditional Routing

---

# Included Logic

## Weighted NLP-Style Scoring

Scores articles based on:
- keyword location
- keyword category
- source reputation

---

## Fuzzy Deduplication

Detects duplicate stories across multiple publishers.

---

## Strategic AI Prompting

Creates structured prompts for:
- trend analysis
- opportunity detection
- competitor intelligence

---

## Conditional Notification Routing

Triggers separate competitor alerts when required.

---

# Setup Instructions

## Step 1 — Configure API Keys

Open `workflow.json` and replace:

```text
YOUR_GROQ_KEY_HERE
```

with your Groq API key.

Replace:

```text
YOUR_CHAT_ID_HERE
```

with your Telegram chat ID.

---

## Step 2 — Import Workflow

Import the JSON file into n8n.

---

## Step 3 — Configure Telegram Nodes

Open both Telegram nodes and attach your Telegram credentials.

Required nodes:
- Main briefing node
- Competitor alert node

---

## Step 4 — Execute Workflow

Run the workflow manually or activate the scheduler.

The system will:
1. Fetch RSS feeds
2. Score articles
3. Remove duplicates
4. Analyze trends
5. Generate AI briefing
6. Send Telegram notifications

---

# Example Monitoring Topics

The workflow is optimized for tracking:

- Workflow automation
- AI tooling
- SaaS products
- No-code platforms
- API infrastructure
- Startup funding
- Competitor launches
- Integration platforms

---

# Reliability Features

- continueOnFail support
- RSS timeout handling
- Retry logic for AI requests
- Structured parsing
- Safe aggregation logic
- Empty-result handling

---

# Future Enhancements

Planned improvements include:

- Reddit API integration
- X / Twitter signal tracking
- PostgreSQL historical storage
- Weekly trend comparison reports
- Sentiment analysis
- Slack integration
- Custom keyword groups
- Dashboard analytics
- Historical trend visualization

---

# Example Workflow Output

The Telegram briefing includes:

- Top ranked articles
- Competitor mentions
- AI market analysis
- Trend summaries
- Opportunity insights
- Threat assessment
- Source analytics

---

# Project Files

```text
workflow.json
README.md
```

---

# Why This Workflow?

Manual market research is repetitive, time-consuming, and difficult to scale.

This workflow automates:
- monitoring,
- filtering,
- analysis,
- summarization,
- and competitor tracking

into a single intelligence pipeline.

The result is a lightweight competitive intelligence system capable of delivering actionable market insights automatically throughout the day.

---

# Built With

- n8n automation
- RSS monitoring
- AI strategic analysis
- Telegram automation
- JavaScript processing
- Weighted scoring algorithms
- Workflow orchestration
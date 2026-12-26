# AI Lead Enrichment, ICP Scoring & Personalized Outreach Pipeline (n8n)

An end-to-end, fault-tolerant **n8n automation pipeline** and browser-based interactive simulator that turns raw inbound leads into qualified, ready-to-send outreach in under **10 seconds per lead**.

## Repository Contents

- `index.html` — Live browser simulator for the 6-node n8n workflow (runs offline with deterministic scoring or connects to live `gpt-4o-mini` if you supply an OpenAI API key).
- `workflow.json` — Ready-to-import n8n workflow definition (OpenAI JSON Mode + Slack Block Kit + Google Sheets / CRM routing).
- `sample-leads.csv` — 5 sample inbound leads spanning Tier A, Tier B, and Disqualified profiles.
- `case-study.md` — Full business problem, architecture, engineering highlights, and measurable impact breakdown.

## Architecture

```text
[Webhook / Typeform / Sheet]
        │
        ▼
[1. Data Hygiene & Dedupe] ──▶ Validates email, flags free domains, extracts root domain
        │
        ▼
[2. Fault-Tolerant Web Scrape] ──▶ Fetches company homepage (graceful fallback on block/timeout)
        │
        ▼
[3. Structured LLM Qualification] ──▶ Strict JSON output: ICP Score (0-100), Tier A/B/C, Pain Points, Custom Email
        │
        ├──▶ [Score >= 75 (Tier A)] ──▶ Instant Slack Rich Alert + CRM Priority Queue
        │
        └──▶ [Score < 75 (Tier B/C)] ──▶ Logged to Nurture/Archive Sheet (zero sales distraction)
```

## Quick Start

### 1. Run the Interactive Simulator Locally

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080` in your browser, pick one of the 5 sample leads (or enter custom fields), and click **Execute n8n Workflow Simulation**.

### 2. Import into n8n

1. Open your self-hosted or cloud n8n instance.
2. Create a new workflow and select **Import from File** → choose `workflow.json`.
3. Configure your OpenAI credential, replace the Slack webhook URL, and set your Google Sheet ID (`Priority_Leads` and `Nurture_And_Archive` tabs).

## Tech Stack

`n8n` · `OpenAI API (JSON Mode)` · `JavaScript (Data Cleaning)` · `HTTP Scraping` · `Slack Block Kit` · `Google Sheets / HubSpot CRM`

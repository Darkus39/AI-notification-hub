# 🔔 AI Notification Hub

> Real-time lead routing and alert system — powered by Gemini AI.

## What It Does

Every inbound lead gets scored, summarized by AI, and routed to the right channel instantly:

1. Receives lead data via webhook
2. Filters leads that have a score attached
3. Gemini AI generates a one-sentence summary of the lead
4. Routes based on priority score:
   - **Score 8+** → Discord urgent alert + Twilio SMS
   - **Score 5–7** → Discord notification + Google Sheets follow-up
   - **Score below 5** → Archived to Google Sheets

## Routing Logic

| Score | Priority | Action |
|---|---|---|
| 8–10 | 🚨 Urgent | Discord alert + SMS — follow up in 15 mins |
| 5–7 | 📬 Medium | Discord notification + added to follow-up sheet |
| 1–4 | 📁 Low | Archived to Google Sheets |

## Tech Stack

- **n8n** — workflow automation
- **Gemini 2.0 Flash** — AI summary generation
- **Discord Webhook** — real-time team notifications
- **Twilio** — urgent SMS alerts
- **Google Sheets** — follow-up and archive tracking

## How to Use

1. Import `ai_notification_hub_workflow.json` into n8n
2. Configure Gemini, Discord Webhook, Twilio, and Google Sheets credentials
3. Send POST requests to the webhook endpoint:
```json
{
  "name": "Client Name",
  "email": "client@email.com",
  "business_type": "E-commerce",
  "budget": "$5,000/month",
  "lead_score": 9,
  "pain_point": "Manual lead qualification",
  "source": "Instagram"
}
```

## Part of Spectre Flow Engine

This workflow is part of the [Spectre Flow](https://spectre-flow-website.vercel.app) AI infrastructure stack.

---
Built by [Ayanokouji](https://github.com/Darkus39) · Spectre Flow

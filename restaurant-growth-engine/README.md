# Restaurant Growth & Engagement Engine (20-Node n8n Pipeline)

![Workflow Canvas](./assets/workflow-canvas.png)

## 🎯 Purpose
Local restaurants often struggle to keep up with viral food trends for social media, respond consistently to customer reviews, and re-engage past happy diners for repeat visits.

This **single, interconnected 20-node n8n pipeline** automates the entire daily growth loop from one trigger:
1. **Local Food Trend → Viral Video Scripts:** Scrapes fresh local food trends, pairs them with the restaurant's signature menu using **Gemini 2.5 Flash**, logs 3 ready-to-film TikTok/Reels scripts to **Google Sheets**, and emails the marketing team.
2. **Dish-Aware Review Triage & HITL Safety Gate:** Reads unreplied reviews, analyzes sentiment and the exact dish mentioned, auto-replies to **4–5★** guests (saving them to the CRM with a `+14 day` comeback date), and escalates **1–3★** complaints to the manager via **Gmail** for human approval before anything is posted publicly.
3. **Trend-Powered 14-Day Promo Re-Engagement:** Automatically emails past happy reviewers whose 14-day follow-up is due—tying **Stage 1's #1 trending food theme** + their favorite past dish + promo code `COMEBACK15`—then marks `promo_sent = TRUE` to prevent duplicate spam.
4. **Daily Owner Growth Digest:** Sends one executive summary email to the restaurant owner after every run.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    T[Daily 9AM Trigger] --> S1[1-6. Local Food Trends RSS → Gemini 3 Video Scripts → Content_Calendar Sheet → Marketing Gmail]
    S1 --> S2[7-11. Read Incoming_Reviews → Gemini Sentiment & Dish Reply → Rating >= 4?]
    S2 -- 4-5★ --> POS[12A-13A. Save to Customer_CRM +14d → Gmail Thank-You]
    S2 -- 1-3★ --> NEG[12B. Gmail Manager HITL Escalation]
    POS --> S3[14-19. Read Customer_CRM Due Today → Inject Stage-1 Trend → Gemini Promo → Gmail → Mark promo_sent=TRUE]
    NEG --> S3
    S3 --> S4[20. Gmail Daily Owner Growth Report]
```

---

## ✅ Requirements

- **n8n** (v1.50+ recommended — Cloud or self-hosted)
- **Google Gemini API Key** (`gemini-2.5-flash`)
- **Google Sheets OAuth2** credential connected in n8n
- **Gmail OAuth2** credential connected in n8n

### Google Sheet Setup (`GOOGLE_SHEET_ID`)
Create one Google Spreadsheet with **3 tabs** and the following header rows:

1. **`Content_Calendar`**
   `run_date` | `top_trend_theme` | `promo_hook` | `scripts_count` | `first_script_title` | `first_script_hook` | `first_script_caption` | `status`
2. **`Incoming_Reviews`**
   `review_id` | `platform` | `reviewer_name` | `reviewer_email` | `rating` | `review_text` | `replied`
3. **`Customer_CRM`**
   `review_id` | `platform` | `reviewer_name` | `reviewer_email` | `rating` | `review_text` | `sentiment` | `mentioned_dish` | `suggested_reply` | `next_promo_date` | `promo_sent`

---

## ⚙️ Environment Variables

Set these in your n8n environment (or replace `$env.*` expressions in the nodes):

| Variable | Example Value | Description |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | `AIza...` | Google Gemini API key |
| `GOOGLE_SHEET_ID` | `1AbC...xYz` | ID of your 3-tab Google Spreadsheet |
| `RESTAURANT_NAME` | `Bicol Table & Grill` | Brand name used in prompts |
| `RESTAURANT_CITY` | `Naga City, Philippines` | Local area for trend tie-ins |
| `SIGNATURE_DISHES` | `Sizzling Bicol Express, Crispy Kare-Kare` | Menu items for video scripts |
| `MARKETING_EMAIL` | `marketing@restaurant.com` | Recipient for daily video scripts |
| `MANAGER_EMAIL` | `manager@restaurant.com` | Recipient for 1–3★ HITL escalations |
| `OWNER_EMAIL` | `owner@restaurant.com` | Recipient for daily growth summary |

---

## 🛠️ Setup & Testing

1. Open n8n → **Workflows → Add Workflow → ⋯ Menu → Import from File** → select `workflow.json`.
2. Open the **Google Sheets** and **Gmail** nodes and select your connected OAuth2 credentials.
3. Add 1–2 sample rows to `Incoming_Reviews` (one `5★` review and one `2★` review with `replied = FALSE`).
4. Click **Test Workflow** in n8n to watch all 20 connected nodes execute end-to-end.

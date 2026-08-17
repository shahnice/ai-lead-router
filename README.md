# AI Lead Scoring & Routing Agent

A lead comes in from a Typeform or a WhatsApp message. Instead of dropping
it straight into a sales rep's inbox, an AI step reads it, scores it 1-100
on company size and buying intent, and n8n routes it automatically: high
scores go to Slack for Enterprise Sales, everything else goes into an
automated Mailchimp drip.

```
Lead: "I need a CRM for my team of 50."
  -> AI score: 88/100 ("mid-sized team, direct need statement")
  -> Routed to: #enterprise-sales on Slack
```

## How it works

```mermaid
flowchart LR
    TF["📝 Typeform<br/>submission"] -->|webhook| N1["n8n: Typeform Webhook"]
    WA["📱 WhatsApp<br/>message"] -->|webhook| N2["n8n: WhatsApp Webhook"]
    N1 --> NL1["Normalize lead<br/>(Typeform)"]
    N2 --> NL2["Normalize lead<br/>(WhatsApp)"]
    NL1 --> LD["Lead Data"]
    NL2 --> LD
    LD --> AI["OpenAI: score 1-100<br/>+ JSON output"]
    AI --> P["Parse AI JSON"]
    P --> IF{"score > 80?"}
    IF -->|yes| SL["Slack:<br/>#enterprise-sales"]
    IF -->|no| MC["Mailchimp:<br/>drip campaign"]
```

| Piece | Role |
|---|---|
| **Typeform / Twilio WhatsApp** | Where the lead's message originates |
| **n8n** | Orchestrates everything: normalize → score → route |
| **OpenAI (`gpt-4o-mini`)** | Scores the lead and returns structured JSON — see [`ai-system-prompts/`](ai-system-prompts/) for the exact prompt |
| **Slack** | Real-time alert to Enterprise Sales for score > 80 |
| **Mailchimp** | Automated nurture drip for everything else |

## Repo contents

| Path | Purpose |
|---|---|
| [`ai-system-prompts/`](ai-system-prompts/) | The exact prompts driving the scoring step, with design notes and few-shot examples. |
| [`lead-routing-workflow.json`](lead-routing-workflow.json) | The n8n workflow export — import this directly. |
| [`docker-compose.yml`](docker-compose.yml) | Spins up a local n8n instance so you can import and run the workflow yourself. |

## Setup

### 1. Start n8n locally

```bash
cd ai-lead-router
cp .env.example .env   # edit as needed
docker compose up -d
```

Open `http://localhost:5678` and log in with the basic-auth credentials
from `.env` (`admin` / `changeme` by default).

### 2. Add credentials in n8n

In **Credentials**, add:
- **OpenAI API** (used by the scoring node)
- **Slack API** (a bot token with `chat:write`, invited to whichever
  channel you route to — the workflow defaults to `#enterprise-sales`)
- **Mailchimp API**, and set `MAILCHIMP_LIST_ID` in `.env` to the target
  audience's list ID

### 3. Import the workflow

**Workflows → Import from File** → select
[`lead-routing-workflow.json`](lead-routing-workflow.json), then attach the
credentials above to the **AI: Extract & Score Lead**, **Slack: Notify
Enterprise Sales**, and **Mailchimp: Add to Drip** nodes.

### 4. Wire up the triggers

- **Typeform**: in your form's webhook settings, point it at the
  **Typeform Webhook** node's production URL.
- **WhatsApp**: point your Twilio WhatsApp sandbox's "WHEN A MESSAGE COMES
  IN" field at the **WhatsApp Webhook** node's production URL.

Activate the workflow.

### 5. Test it without either integration

```bash
# Simulate a WhatsApp lead
curl -X POST http://localhost:5678/webhook/lead-whatsapp \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'From=whatsapp:+15551234567&ProfileName=Jordan&Body=I need a CRM for my team of 50'

# Simulate a Typeform lead
curl -X POST http://localhost:5678/webhook/lead-typeform \
  -H 'Content-Type: application/json' \
  -d '{"form_response":{"answers":[
        {"field":{"ref":"name"},"type":"text","text":"Jordan"},
        {"field":{"ref":"email"},"type":"email","email":"jordan@example.com"},
        {"field":{"ref":"company_size"},"type":"number","number":50}
      ]}}'
```

Check the n8n execution log to confirm the lead was scored and routed to
the expected branch.

<!-- Add a GIF here: a lead coming in and the Slack message / Mailchimp
     contact appearing. -->

## Extending it

- **Terse WhatsApp messages**: see
  [`ai-system-prompts/lead-interview-agent-prompt.md`](ai-system-prompts/lead-interview-agent-prompt.md)
  for an optional bounded-interview step to densify one-line messages
  before scoring.
- **Different score threshold or extra tiers**: the routing decision is a
  plain n8n IF node on `score` — add more branches or change the cutoff
  without touching the AI prompt.
- **Different CRM/notify targets**: Slack and Mailchimp are the last two
  nodes in the chain and only depend on the normalized lead fields
  (`name`, `email`, `phone`, `message`, `score`, `reason`) — swap either
  for HubSpot, a database insert, etc. without changing anything upstream.

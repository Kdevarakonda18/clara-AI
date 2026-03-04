# AI Voice Agent Auto-Provisioning Workflow

An n8n automation that takes raw business data (a website scrape or onboarding call transcript) and automatically provisions a fully configured AI voice agent on **Retell AI** — including a knowledge base, LLM, and agent — with zero manual setup.

---

## What It Does

This workflow runs two parallel pipelines that ultimately create a production-ready voice agent:

### Pipeline 1 — New Client Onboarding (Webhook trigger)
Triggered when a new client is onboarded. Turns raw website content into a live Retell AI agent.

**Flow:**
```
Webhook → Download website file (Google Drive)
        → AI Agent (Knowledge Base Architect)
        → AI Agent1 (VAPI System Prompt Engineer)
        → AI Agent2 (Voice UX Copywriter)
        → Code (assemble payload + binary KB file)
        → HTTP: Create Knowledge Base (Retell AI)
        → HTTP: Create Retell LLM
        → HTTP: Create Agent
        → Append results to Google Sheet
```

### Pipeline 2 — Transcript-Based Agent Update (Manual trigger)
Triggered manually. Parses an onboarding call transcript and updates an existing agent's prompt with extracted configuration details.

**Flow:**
```
Manual Trigger → Download transcript file (Google Drive)
               → AI Agent3 (Transcript Data Extractor → JSON)
               → Code (clean + parse JSON)
               → Get row from Google Sheet (fetch existing LLM ID)
               → HTTP: Update Retell LLM (PATCH with enriched prompt)
```

---

## Node Breakdown

| Node | Role |
|---|---|
| **Webhook** | Entry point for new client onboarding requests |
| **Manual Trigger** | Entry point for transcript-based agent updates |
| **Download file** | Downloads raw website scrape from Google Drive |
| **Download file1** | Downloads onboarding call transcript from Google Drive |
| **AI Agent** | Converts raw website text into a structured knowledge base (zero data loss) |
| **AI Agent1** | Writes a complete VAPI-style system prompt from the knowledge base |
| **AI Agent2** | Generates a short, natural welcome message for the agent (<150 chars) |
| **AI Agent3** | Extracts structured JSON configuration from an onboarding call transcript |
| **Groq Chat Model** | Powers AI Agents 1, 2, and 3 using `meta-llama/llama-4-scout-17b-16e-instruct` |
| **Groq Chat Model1** | Powers AI Agent 3 (transcript extractor) |
| **Code in JavaScript** | Assembles the final payload: system prompt, welcome message, and KB file (base64) |
| **Code in JavaScript1** | Strips markdown fences and parses JSON output from AI Agent3 |
| **HTTP Request2** | `POST /create-knowledge-base` — uploads KB file to Retell AI |
| **HTTP Request3** | `POST /create-retell-llm` — creates the LLM with system prompt + KB attached |
| **HTTP Request4** | `POST /create-agent` — creates the full voice agent (voice, behavior, tools, etc.) |
| **HTTP Request6** | `PATCH /update-retell-llm` — updates an existing agent's prompt with transcript data |
| **Append row in sheet** | Logs `llm_id` and agent prompt to a tracking Google Sheet |
| **Get row(s) in sheet** | Retrieves existing `llm_id` for a client to support prompt updates |

---

## AI Agent Prompts

### Agent 1 — Knowledge Base Architect
- Input: Raw scraped website text
- Output: Structured document with sections: `[Company Overview]`, `[Products/Services]`, `[Pricing]`, `[FAQs]`, `[Contact & Hours]`, `[Policies]`, `[Other]`
- Rules: No summarization, no data loss, remove only HTML artifacts and boilerplate

### Agent 2 — System Prompt Engineer
- Input: Structured knowledge base
- Output: A complete VAPI agent system prompt (≤800 tokens, voice-optimized, second-person)
- Handles: Q&A, message taking, booking, human escalation, fallback behavior

### Agent 3 — Voice UX Copywriter
- Input: Structured knowledge base
- Output: A 1–3 sentence welcome message (≤150 characters), warm and natural for voice

### Agent 4 — Transcript Data Extractor
- Input: Raw onboarding call transcript
- Output: Strict JSON with fields for business hours, pricing, phone setup, notifications, after-hours policy, emergency handling, and go-live plan

---

## Retell AI Agent Configuration

The created agent (`HTTP Request4`) is configured with:

- **Voice:** `cartesia-Cimo` (fallback: `minimax-Cimo`), model `sonic-2`
- **Name:** `Jarvis`
- **Language:** `en-US`
- **LLM Model:** `gpt-4.1` (high priority, temperature 0, strict tool call mode)
- **Features:** Dynamic voice speed, dynamic responsiveness, backchannel (`yeah`, `uh-huh`), voicemail detection, noise cancellation, PII redaction (post-call), guardrails (harassment, jailbreak topics)
- **Post-call analysis:** Customer name extraction, sentiment evaluation, outcome summary
- **Tools:** `end_call`
- **Max call duration:** 60 minutes | **Silence timeout:** 10 minutes

---

## Prerequisites

### Credentials Required
| Service | Credential |
|---|---|
| Retell AI | API Key (Bearer token) |
| Google Drive | OAuth2 (two accounts configured) |
| Google Sheets | OAuth2 |
| Groq | API Key (`Groq account 2`) |

### Google Sheets Tracking Sheet
The workflow reads/writes to a sheet named **`retell`** (Sheet1) with columns:
- `llm id`
- `agent prompt`

---

## Setup Instructions

1. **Import** the workflow JSON into your n8n instance.
2. **Configure credentials** for Retell AI, Google Drive, Google Sheets, and Groq in n8n's credential manager.
3. **Update the Retell API key** in HTTP Request nodes 2, 3, 4, and 6.
4. **Set the Google Drive file IDs** in the Download file nodes to point to your website scrape and transcript files.
5. **Update the Google Sheet ID** in the Append/Get sheet nodes to point to your tracking spreadsheet.
6. **Activate the workflow** to enable the webhook endpoint.

---

## Triggering the Workflow

**Pipeline 1 (new client setup):**
Send a `POST` request to your n8n webhook URL:
```
POST https://<your-n8n-instance>/webhook/34f474f4-b38e-44a5-a707-51388fe2d903
```

**Pipeline 2 (transcript update):**
Click **"Execute Workflow"** manually in the n8n editor after placing the transcript file in the configured Google Drive location.

---

## Output

After a successful run, the workflow will have:
- ✅ Created a knowledge base on Retell AI
- ✅ Created a Retell LLM with system prompt and KB attached
- ✅ Created a fully configured voice agent
- ✅ Logged the LLM ID and agent prompt to Google Sheets

Good questions. Let me break both down.

This isn't one giant workflow — that's not how you'd build it in production (single points of failure, unreadable, can't be triggered independently). It splits into 4 workflows:

![1788921662275](image/implement/1788921662275.png)

I'm building all 4 as real, importable n8n JSON now.

How to import: In n8n → Workflows → Import from File (or Ctrl+V on the canvas) → one JSON at a time. After importing, each node with a red warning needs its credential picked from your n8n Credentials store (Gmail, Postgres, Anthropic, OpenAI, Pinecone, Slack, HubSpot, ClickUp, Google Docs/Drive, AWS S3) — I put placeholder credential names/IDs so nothing runs with fake keys by accident. Set settings → errorWorkflow in workflows 1 and 2 to point at workflow 3's ID once it's imported (n8n needs the actual workflow ID, not the name).

The real-life problem this solves

Bid managers at firms that respond to government/enterprise RFPs lose most of their week to work that isn't actually writing the proposal:

Triage burden — RFPs land by email or portal at random times, on a hard deadline. Someone has to open every one, read 40+ pages, and decide fast whether it's even worth pursuing. Miss a deadline and you lose the deal before you even start.
Inconsistent go/no-go decisions — without a system, "should we bid this?" comes down to whoever happened to read it that day, not the company's actual track record.
Slow, manual setup — once you decide to bid, someone manually creates the CRM opportunity, sets up a project with the right task breakdown, and starts a blank Google Doc — usually a half-day of admin before any real writing happens.
Reinventing past work — teams rewrite past-performance and capability sections from scratch each time instead of reusing what already won previous bids.
Nothing tracked — no audit trail of what was received, when, who approved it, or why it was passed on.

This system compresses that entire admin cycle — read, decide, set up, draft skeleton — from hours to minutes, keeps a human in the loop only for the one decision that actually needs judgment (the go/no-go approve/reject), and makes sure every RFP that comes in is logged, scored consistently, and never silently dropped.

```
curl.exe -X POST "https://frostily-science-degrading.ngrok-free.dev/webhook-test/rfp-intake" -F "attachment_0=@D:\AUTOMATION\N8N PROJECTS\PROMPT 2 ENTERPRISE RFP INTELLIGENCE ENGINE\Sample_City_IT_Modernization_RFP.pdf;type=application/pdf" -F "client_id=default_client" -F "file_name=Sample_City_IT_Modernization_RFP.pdf"
```

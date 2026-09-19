
# 🚀 Autonomous Multi-Agent RFP Processing & Capability Engine

> **Enterprise-grade, event-driven RFP automation platform built with n8n, Google Gemini, PostgreSQL, Pinecone, HubSpot, ClickUp, Slack, Gmail, PagerDuty, and Google Workspace.**

An autonomous AI-powered system that transforms the traditionally manual **Request for Proposal (RFP)** lifecycle into an intelligent, event-driven workflow.

The platform automatically ingests RFP opportunities, extracts and evaluates requirements using Google Gemini, performs bid/no-bid analysis, creates CRM and project-management records, retrieves relevant organizational capabilities using RAG, generates evidence-backed proposal outlines, and coordinates operations through enterprise communication and incident-management systems.

---

## 🧠 What This System Does

The platform manages the RFP lifecycle from **opportunity discovery → AI evaluation → human approval → proposal execution → knowledge retrieval → operational monitoring**.

### Core Capabilities

* 📥 Automated RFP ingestion
* 🔐 SHA-256 content hashing & idempotency
* 🧠 LLM-powered structural RFP extraction
* 📊 Automated 0–100 bid/no-bid scoring
* ⚠️ Risk and eligibility analysis
* 👤 Human-in-the-loop approval through Slack
* 🏢 Automated HubSpot CRM pipeline creation
* 📋 ClickUp evaluation-task generation
* 🔎 Retrieval-Augmented Generation using Pinecone
* 📚 Historical proposal/capability knowledge base
* ✍️ Evidence-backed proposal generation
* 📄 Automated Google Docs creation
* 🗄️ PostgreSQL state management
* 🚨 Enterprise error handling & Dead Letter Queue
* 📟 PagerDuty incident escalation
* 📢 Slack operational notifications
* 📧 Gmail proposal kickoff notifications

---

# 🏗️ System Architecture

```text
                    ┌─────────────────────────┐
                    │ Gmail / Vendor Portals  │
                    └────────────┬────────────┘
                                 │
                                 ▼
        ┌──────────────────────────────────────────────┐
        │       WORKFLOW 1 — RFP INGESTION             │
        │                                              │
        │  Extract → Hash → Deduplicate → Parse       │
        │             ↓                                │
        │       Gemini AI Evaluation                   │
        │             ↓                                │
        │       Bid / No-Bid Score                     │
        │             ↓                                │
        │       PostgreSQL Persistence                 │
        │             ↓                                │
        │       Slack Approval Request                 │
        └─────────────────────┬────────────────────────┘
                              │
                    Human Approval
                    Approve / Decline
                              │
                              ▼
        ┌──────────────────────────────────────────────┐
        │       WORKFLOW 2 — EXECUTION ENGINE          │
        │                                              │
        │  State Transition → APPROVED                 │
        │              │                               │
        │      ┌───────┴────────┐                      │
        │      ▼                ▼                      │
        │  HubSpot           ClickUp                   │
        │  Deal              Tasks                     │
        │      │                │                      │
        │      └───────┬────────┘                      │
        │              ▼                               │
        │       Pinecone RAG                           │
        │              ↓                               │
        │       Gemini Proposal                        │
        │              ↓                               │
        │       Google Docs                            │
        │              ↓                               │
        │       PostgreSQL Sync                        │
        │              ↓                               │
        │       Slack + Gmail                          │
        └──────────────────────────────────────────────┘

                              ▲
                              │
                     Failure / Exception
                              │
                              ▼
        ┌──────────────────────────────────────────────┐
        │       WORKFLOW 3 — ERROR HANDLER              │
        │                                              │
        │  Global Error Trigger                        │
        │          ↓                                   │
        │  Error Classification                        │
        │          ↓                                   │
        │  PostgreSQL Dead Letter Queue                │
        │          ↓                                   │
        │  PagerDuty + Slack Escalation                │
        └──────────────────────────────────────────────┘


        ┌──────────────────────────────────────────────┐
        │       WORKFLOW 4 — KNOWLEDGE BACKFILL        │
        │                                              │
        │ Google Drive Past Proposals                  │
        │          ↓                                   │
        │ Document Extraction                          │
        │          ↓                                   │
        │ Chunking                                     │
        │          ↓                                   │
        │ Gemini Embeddings                            │
        │          ↓                                   │
        │ Pinecone Capability Namespace                │
        └──────────────────────────────────────────────┘
```

---

# 🔄 End-to-End RFP Lifecycle

```text
RFP Received
     │
     ▼
Content Extraction
     │
     ▼
SHA-256 Hash
     │
     ▼
Idempotency Check
     │
     ├── Duplicate ──► Stop
     │
     ▼
Gemini Structural Analysis
     │
     ▼
Eligibility + Risk Analysis
     │
     ▼
Bid Score (0–100)
     │
     ▼
PostgreSQL
     │
     ▼
Slack Go / No-Go Approval
     │
     ├── Decline ──► Closed
     │
     ▼
Approved
     │
     ├───────────────┐
     ▼               ▼
HubSpot           ClickUp
Deal              Tasks
     │               │
     └───────┬───────┘
             ▼
       Pinecone RAG
             │
             ▼
      Gemini Proposal
             │
             ▼
       Google Docs
             │
             ▼
       PostgreSQL
             │
             ▼
      Slack + Gmail
```

---

# 🧩 Workflow Architecture

## Workflow 1 — RFP Ingestion & Bid Evaluation

### Purpose

Automatically discover and evaluate incoming RFP opportunities before committing organizational resources.

### Pipeline

```text
Gmail / Vendor Webhook
        ↓
Document Extraction
        ↓
SHA-256 Hash
        ↓
PostgreSQL Idempotency Check
        ↓
Gemini Structural Extraction
        ↓
Eligibility Analysis
        ↓
Bid Score
        ↓
Risk Detection
        ↓
PostgreSQL Persistence
        ↓
Slack Approval
```

### AI Extraction

Gemini extracts structured information such as:

* Project title
* Issuing organization
* Submission deadline
* Estimated budget
* Scope
* Eligibility requirements
* Evaluation criteria
* Required certifications
* Submission method
* Contact information

### Bid Evaluation

The AI evaluates:

* Strategic fit
* Technical capability
* Required certifications
* Staffing requirements
* Delivery complexity
* Budget attractiveness
* Timeline feasibility
* Compliance requirements
* Identified risks

The result is converted into a **0–100 bid score** with an accompanying rationale and risk flags.

---

# 🤝 Human-in-the-Loop Approval

AI does not automatically commit the organization to every opportunity.

After evaluation, the system sends an interactive Slack approval message.

```text
┌─────────────────────────────────────┐
│ 🚀 New RFP Opportunity              │
│                                     │
│ Project: Enterprise AI Platform     │
│ Score: 87 / 100                     │
│ Budget: $250K                       │
│ Deadline: 30 Days                   │
│                                     │
│ ⚠️ Risks:                          │
│ • Certification requirement         │
│ • Aggressive delivery timeline      │
│                                     │
│ [ ✅ APPROVE ]  [ ❌ DECLINE ]      │
└─────────────────────────────────────┘
```

This creates a **human-in-the-loop control point** before expensive downstream operations begin.

---

# ⚙️ Workflow 2 — Post-Approval Execution Engine

Once an RFP is approved, the execution pipeline begins automatically.

### State Transition

```text
pending_review
      ↓
approved
      ↓
in_progress
```

### CRM Automation

Creates a HubSpot deal containing:

* RFP title
* Client
* Budget
* Target closing date
* Proposal pipeline stage
* RFP metadata

### Project Automation

Evaluation criteria are converted into ClickUp tasks.

Example:

```text
RFP
│
├── Technical Evaluation
├── Compliance Requirements
├── Pricing Analysis
├── Security Requirements
├── Staffing Requirements
└── Proposal Review
```

---

# 🧠 RAG-Powered Proposal Intelligence

The proposal generation engine uses **Retrieval-Augmented Generation (RAG)** instead of asking the LLM to generate a proposal purely from its internal knowledge.

```text
RFP Scope
   │
   ▼
Gemini Embedding
   │
   ▼
Pinecone Semantic Search
   │
   ▼
Historical Capabilities
   │
   ├── Previous Proposals
   ├── Case Studies
   ├── Technical Documents
   └── Capability Evidence
   │
   ▼
Relevant Context
   │
   ▼
Gemini
   │
   ▼
Evidence-Backed Proposal Outline
```

Each client receives an isolated Pinecone namespace:

```text
<client_id>-capability-library
```

This enables client-specific retrieval and reduces the risk of mixing knowledge across organizations.

---

# 📚 Workflow 4 — Capability Knowledge Backfill

Historical proposals and technical documents are converted into a searchable organizational knowledge base.

### Pipeline

```text
Google Drive
     ↓
Document Discovery
     ↓
Google Docs Extraction
     ↓
Text Cleaning
     ↓
Chunking
     ↓
Gemini Embeddings
     ↓
Pinecone Upsert
```

### Vector Metadata

Each vector stores metadata such as:

```json
{
  "doc_name": "previous_ai_platform_proposal",
  "chunk_text": "...",
  "doc_type": "proposal",
  "client_id": "client_001"
}
```

This allows the proposal engine to retrieve **specific evidence from previous work** rather than generating unsupported claims.

---

# 🚨 Workflow 3 — Enterprise Error Handler

Production automation needs failure handling.

Any critical failure from the ingestion or execution workflows is routed to the centralized error workflow.

### Error Pipeline

```text
Workflow Failure
       ↓
Global Error Trigger
       ↓
Execution Metadata
       ↓
Failed Node Identification
       ↓
Severity Classification
       ↓
PostgreSQL DLQ
       ↓
PagerDuty
       ↓
Engineering Slack Alert
```

### Captured Information

* Workflow name
* Execution ID
* Failed node
* Error message
* Stack trace
* Client ID
* Severity
* Timestamp

### Severity

```text
CRITICAL
├── Database failure
├── AI generation failure
├── RFP ingestion failure
└── State synchronization failure

WARNING
├── Notification failure
├── Non-critical API issue
└── Optional enrichment failure
```

---

# 🗄️ Database Architecture

The platform uses PostgreSQL as the **system of record and workflow state store**.

## Clients

```sql
clients
├── id
├── name
├── slack_channel
└── created_at
```

## RFPs

```sql
rfps
├── id
├── client_id
├── source
├── source_ref
├── file_hash
├── project_title
├── issuing_org
├── submission_deadline
├── estimated_budget
├── scope_summary
├── eligibility_requirements
├── evaluation_criteria
├── required_certifications
├── submission_method
├── contact_email
├── go_score
├── go_rationale
├── risk_flags
├── status
├── approved_by
├── approved_at
├── hubspot_deal_id
└── draft_doc_url
```

## Dead Letter Queue

```sql
dead_letter_queue
├── id
├── client_id
├── failed_node
├── error_detail
├── severity
├── workflow_name
└── created_at
```

---

# 🔐 Idempotency & Reliability

The system uses SHA-256 hashing to prevent duplicate RFP processing.

```text
RFP Document
     ↓
SHA-256
     ↓
file_hash
     ↓
PostgreSQL UNIQUE Constraint
     ↓
Duplicate?
   /     \
 YES      NO
  ↓        ↓
STOP     PROCESS
```

This prevents the same RFP from accidentally creating:

* Multiple CRM deals
* Duplicate ClickUp tasks
* Duplicate proposal documents
* Duplicate AI processing costs

---

# 🛠️ Technology Stack

| Layer               | Technology                 |
| ------------------- | -------------------------- |
| Orchestration       | n8n                        |
| LLM                 | Google Gemini              |
| Embeddings          | Gemini Embeddings          |
| Relational DB       | PostgreSQL 14+             |
| Vector DB           | Pinecone                   |
| CRM                 | HubSpot                    |
| Project Management  | ClickUp                    |
| Documents           | Google Drive / Google Docs |
| Notifications       | Slack                      |
| Email               | Gmail                      |
| Incident Management | PagerDuty                  |
| Architecture        | Event-driven automation    |
| AI Pattern          | RAG + Human-in-the-loop    |

---

# 🔑 Required Credentials

The following integrations are required.

### PostgreSQL

* Database
* Host
* Port
* Username
* Password
* SSL configuration where required

### Google

* Google Cloud Project
* Drive API
* Docs API
* OAuth2 credentials

### Gemini

* Gemini API key

### Pinecone

* API key
* Index host
* Correct embedding dimension

### HubSpot

Private App token with:

```text
crm.objects.deals.write
```

### ClickUp

* API token
* Workspace access
* Target List ID

### Slack

Bot OAuth token with required permissions such as:

```text
chat:write
channels:read
```

### PagerDuty

* Events API integration key

---

# 📦 Database Setup

Execute the database migration before importing the workflows.

```sql
CREATE TABLE IF NOT EXISTS clients (
  id VARCHAR(255) PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  slack_channel VARCHAR(100),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS rfps (
  id SERIAL PRIMARY KEY,
  client_id VARCHAR(255) REFERENCES clients(id) ON DELETE SET NULL,
  source VARCHAR(50) DEFAULT 'gmail',
  source_ref VARCHAR(255),
  file_hash VARCHAR(64) UNIQUE NOT NULL,
  project_title VARCHAR(255),
  issuing_org VARCHAR(255),
  submission_deadline TIMESTAMP WITH TIME ZONE,
  estimated_budget VARCHAR(100),
  scope_summary TEXT,
  eligibility_requirements JSONB,
  evaluation_criteria JSONB,
  required_certifications JSONB,
  submission_method VARCHAR(255),
  contact_email VARCHAR(255),
  raw_text_s3_key TEXT,
  go_score INT,
  go_rationale TEXT,
  risk_flags JSONB,
  status VARCHAR(50) DEFAULT 'pending_review',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  approved_by VARCHAR(255),
  approved_at TIMESTAMP WITH TIME ZONE,
  hubspot_deal_id VARCHAR(255),
  draft_doc_url TEXT
);

CREATE TABLE IF NOT EXISTS dead_letter_queue (
  id SERIAL PRIMARY KEY,
  client_id VARCHAR(255),
  failed_node VARCHAR(255),
  error_detail JSONB,
  severity VARCHAR(50),
  workflow_name VARCHAR(255),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_rfps_file_hash
ON rfps(file_hash);

CREATE INDEX IF NOT EXISTS idx_rfps_status
ON rfps(status);
```

---

# 🚀 Deployment

## 1. Configure PostgreSQL

Create the database and execute the migration above.

---

## 2. Import n8n Workflows

Import the four workflow definitions into n8n:

```text
01 - RFP Ingestion & Evaluation
02 - RFP Post-Approval Execution
03 - Enterprise Error Handler
04 - Client Capability Backfill
```

---

## 3. Configure Error Workflow

Configure:

```text
Workflow 1
    ↓
Error Workflow → Workflow 3

Workflow 2
    ↓
Error Workflow → Workflow 3
```

---

## 4. Configure Credentials

Connect:

```text
PostgreSQL
Google Drive
Google Docs
Gemini
Pinecone
HubSpot
ClickUp
Slack
Gmail
PagerDuty
```

---

## 5. Initialize Knowledge Base

Place historical proposals and technical documentation inside the configured Google Drive folder.

Run Workflow 4 with:

```text
client_id
folder_id
```

The workflow will create the corresponding Pinecone capability namespace.

---

## 6. Activate Automation

Activate:

```text
Workflow 1
Workflow 2
Workflow 3
```

Workflow 4 can be triggered manually or scheduled for periodic backfills.

---

# 📁 Recommended Project Structure

```text
rfp-automation-engine/
│
├── workflows/
│   ├── 01-rfp-ingestion.json
│   ├── 02-post-approval-execution.json
│   ├── 03-error-handler.json
│   └── 04-capability-backfill.json
│
├── database/
│   └── schema.sql
│
├── prompts/
│   ├── rfp-extraction.md
│   ├── bid-scoring.md
│   └── proposal-generation.md
│
├── docs/
│   ├── architecture.md
│   └── deployment.md
│
├── .env.example
├── README.md
└── LICENSE
```

---

# 📊 Example RFP Evaluation Output

```json
{
  "project_title": "Enterprise AI Transformation Platform",
  "issuing_org": "Example Corporation",
  "submission_deadline": "2026-10-15T17:00:00Z",
  "estimated_budget": "$250,000",
  "go_score": 87,
  "risk_flags": [
    "Required enterprise certification",
    "Aggressive implementation timeline"
  ],
  "go_rationale": "Strong technical alignment and sufficient organizational capability with manageable compliance risks.",
  "status": "pending_review"
}
```

---

# 🎯 Design Principles

### 1. Event-Driven

Workflows react to events instead of relying on one giant linear automation.

### 2. Human-in-the-Loop

AI recommends decisions while humans retain control over business-critical commitments.

### 3. Idempotent

Duplicate RFPs are detected before downstream processing.

### 4. State-Aware

PostgreSQL maintains the authoritative lifecycle state of every RFP.

### 5. Evidence-Grounded

Proposal generation uses organizational knowledge retrieved through Pinecone RAG.

### 6. Observable

Failures are persisted into a Dead Letter Queue and escalated to operations.

### 7. Modular

Each workflow owns a specific business responsibility and can evolve independently.

---

# 💡 Why This Is More Than an n8n Automation

This project demonstrates the design of an **AI-powered enterprise workflow system**, combining:

```text
LLMs
 +
RAG
 +
Vector Search
 +
Event-Driven Architecture
 +
Human-in-the-Loop
 +
State Management
 +
API Orchestration
 +
Observability
 +
Failure Recovery
```

Rather than simply connecting APIs together, the platform implements an autonomous decision and execution pipeline around a real enterprise business process.

---

# 🔮 Future Improvements

Potential production extensions include:

* Multi-model routing
* Confidence-based AI approval thresholds
* Automated proposal quality scoring
* RFP deadline monitoring
* Vendor portal browser automation
* Advanced RBAC
* Audit logging
* Cost tracking per RFP
* LLM observability
* Prompt/version management
* Automated retry policies
* Queue-based asynchronous execution
* Proposal version control
* Evaluation-score optimization
* Multi-client tenant isolation
* Automated compliance verification

---

# 📈 Business Impact

A production deployment of this architecture can reduce manual effort across:

```text
RFP Discovery
      ↓
Requirement Analysis
      ↓
Bid Qualification
      ↓
CRM Entry
      ↓
Task Creation
      ↓
Capability Research
      ↓
Proposal Preparation
      ↓
Team Coordination
```

The result is a centralized **RFP intelligence and execution engine** capable of moving an opportunity from raw document to structured, actionable proposal workflow with minimal manual coordination.

---

# 👨‍💻 Project Focus

This project demonstrates practical experience with:

* AI Engineering
* Generative AI
* Agentic Workflows
* Retrieval-Augmented Generation
* LLM orchestration
* Vector databases
* Enterprise automation
* API integration
* Event-driven systems
* Human-in-the-loop architecture
* Database state management
* Error handling
* Production workflow design

---

# ⭐ Key Takeaway

> **An autonomous RFP operating system that combines AI reasoning, organizational knowledge retrieval, enterprise integrations, human approval, and production-grade workflow reliability.**

Built with **n8n + Gemini + Pinecone + PostgreSQL + HubSpot + ClickUp + Google Workspace + Slack + PagerDuty**.

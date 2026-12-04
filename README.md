# NOVA — Enterprise Multi-Agent E-Commerce Support & RAG System

An enterprise multi-agent customer support system for **NovaMart** built with the **Strands Agents SDK** and **Amazon Bedrock AgentCore**. It coordinates specialized AI agents across DynamoDB order/customer lookups, **parallel Multi-Agent RAG** over Amazon Bedrock Knowledge Bases (backed by S3 Vectors), Bedrock Guardrails, AgentCore Runtime, AgentCore Memory, and end-to-end CloudWatch & AWS X-Ray observability.

---

## Architecture

```text
Customer Request
      │
      ▼
OrchestratorAgent  (Claude Haiku 4.5 — routing & WorkflowState management)
      │
      ├──► InventoryAgent        (Claude Sonnet 4.5 — DynamoDB order & tier facts)
      │
      ├──► PolicyAgent           (Claude Sonnet 4.5 — Multi-Agent RAG coordinator)
      │        ├──► ReturnsPolicyRetrieverAgent   (Bedrock KB: Returns, parallel)
      │        ├──► ShippingPolicyRetrieverAgent  (Bedrock KB: Shipping, parallel)
      │        └──► WarrantyPolicyRetrieverAgent  (Bedrock KB: Warranty, parallel)
      │
      ├──► RefundAgent           (Claude Sonnet 4.5 — eligibility & DynamoDB refund write)
      │
      └──► CommunicationAgent    (Claude Sonnet 4.5 — empathetic final customer response)
```

Shared session context is stored in DynamoDB (`WorkflowStateTable`) using **versioned optimistic locking** (`_read_workflow_state` → worker execution → `_update_workflow_state` with `expected_version`).

---

## Key Features

- **Multi-Agent Orchestration**: Strict routing rules separate fact gathering (`InventoryAgent`), policy retrieval (`PolicyAgent`), eligibility decisions (`RefundAgent` — 30-day Standard / 60-day Premium windows), and final customer communication (`CommunicationAgent`). Arithmetic queries route directly to `CommunicationAgent`.
- **Parallel Multi-Agent RAG**: `PolicyAgent.search_all_policies` fans out concurrently across three dedicated retriever sub-agents via `ThreadPoolExecutor(max_workers=3)` and `as_completed()`, querying three Bedrock Knowledge Bases backed by **S3 Vectors** and `amazon.titan-embed-text-v2:0`.
- **Bedrock Guardrails (`STANDARD` tier)**: Enforces content filters (`SEXUAL`/`VIOLENCE`/`HATE` = `HIGH`, `INSULTS`/`MISCONDUCT` = `MEDIUM`), PII redaction/blocking (blocks credit cards & SSNs; anonymizes email & phone), managed profanity filtering, and denied topics (competitor products, pricing negotiations excluding arithmetic calculations, legal threats) with a published numbered version.
- **AgentCore Runtime & Memory**: Packaged and deployed via the **AgentCore CLI** (`@aws/agentcore@0.30.0`, `CodeZip` + CDK) with **AgentCore Memory** (`summaryMemoryStrategy` / `SUMMARIZATION`, 7-day retention).
- **Observability**: End-to-end distributed tracing to **AWS X-Ray** (`NovaMart-Orchestrator` → Worker → `KnowledgeBase:*` service map) via CloudWatch Transaction Search (100% sampling) and structured `INFO` logging to CloudWatch Logs.

---

## Repository Structure

```text
Nova/
├── README.md                              # Project overview (this file)
├── .gitignore                             # Excludes secrets, .env, account configs, build/cdk/venv artifacts
└── starter/
    ├── config.py                          # Lazy CloudFormation export & .env configuration loader
    ├── requirements.txt                   # Python dependencies
    ├── .env.example                       # Environment template (copy to .env locally)
    ├── README.md                          # Detailed setup and task guide
    ├── src/
    │   ├── agent_orchestrator.py          # Multi-agent graph, guardrails, deploy, memory & observability
    │   ├── agent_observability.py         # X-Ray tracer, @tool decorator, CloudWatch Logs setup
    │   ├── agent_utils.py                 # Terminal trace UI & stdout proxy
    │   ├── agentcore_cli.py               # AgentCore CLI wrapper
    │   ├── bedrock_kb_retrieval.py        # Bedrock Knowledge Base retrieve() helper
    │   └── demo.py                        # Single-request local demo runner
    ├── infrastructure/
    │   ├── starter_stack.yaml             # CloudFormation: DynamoDB, S3, S3 Vectors, IAM, CloudWatch
    │   ├── seed_data.py                   # Deterministic DynamoDB & S3 policy document seeder
    │   └── cleanup.py                     # Full AWS resource teardown script
    ├── agentcore/                         # AgentCore CLI project template & CDK stack
    ├── diagrams/                          # Architecture & request flow diagrams
    ├── SCREENSHOTS/                       # Verification screenshots (120/120 tests, KBs, X-Ray Service Map)
    └── tests/
        └── test_agent.py                  # Automated validation suite (120 pts)
```

---

## Setup & Deployment

1. **Prerequisites**: Python 3.12+, Node.js 20+, `uv`, AWS credentials (`us-east-1`), Bedrock model access (Claude Haiku 4.5, Claude Sonnet 4.5, Titan Text Embeddings V2), and `@aws/agentcore@0.30.0`:
   ```bash
   cd starter
   pip install -r requirements.txt
   npm install -g @aws/agentcore@0.30.0
   ```
2. **Deploy Base Infrastructure & Seed Data**:
   Deploy `starter/infrastructure/starter_stack.yaml` as stack `udacity-agentcore` (`CAPABILITY_NAMED_IAM`), then run:
   ```bash
   python infrastructure/seed_data.py
   python config.py
   ```
3. **Create & Sync Bedrock Knowledge Bases**:
   Create three Self-managed Knowledge Bases in Amazon Bedrock (`amazon.titan-embed-text-v2:0`, existing S3 Vectors bucket and indexes `returns-policy-index`, `shipping-policy-index`, `warranty-policy-index`), sync their S3 data sources, and copy `.env.example` → `.env` with `RETURNS_KB_ID`, `SHIPPING_KB_ID`, and `WARRANTY_KB_ID`.
4. **Deploy to AgentCore Runtime**:
   ```bash
   python src/agent_orchestrator.py deploy
   ```
   Add the printed `AGENTCORE_RUNTIME_ARN`, `GUARDRAIL_ID`, and `GUARDRAIL_VERSION` to `starter/.env`.
5. **Run Live Scenarios & Full Test Suite**:
   ```bash
   python src/agent_orchestrator.py test
   python tests/test_agent.py all
   ```
6. **Clean Up AWS Resources**:
   ```bash
   python infrastructure/cleanup.py --yes
   ```

---

## Security & Secrets Hygiene

All sensitive and account-specific config files are excluded via `.gitignore` and never committed, including `.env`, `starter/agentcore/agentcore.json`, `starter/agentcore/aws-targets.json`, `starter/agentcore/.cli/`, `starter/build/`, and local virtual environments.

# NovaMart AI Customer Support: Multi-Agent RAG on Amazon Bedrock AgentCore

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-AgentCore-FF9900?logo=amazonaws&logoColor=white)
![Strands Agents](https://img.shields.io/badge/Strands%20Agents-SDK-232F3E)
![Claude](https://img.shields.io/badge/Claude-Haiku%204.5%20%7C%20Sonnet%204.5-D97757)
![Tests](https://img.shields.io/badge/tests-120%2F120-brightgreen)

This is a customer-support system for a fictional online retailer, **NovaMart**. Five AI agents work together to answer customer questions. They check orders, decide return eligibility, answer policy questions from company documents and write the reply to the customer. All of it is grounded in real data, protected by guardrails, and traced end to end.

The system runs locally and is also deployed to **Amazon Bedrock AgentCore Runtime**. It passes all **120/120 points** of the project's automated test suite.

---

## Highlights

- **A multi-agent design with a coordinator.** An orchestrator (Claude Haiku 4.5) routes each request to four specialist agents (Claude Sonnet 4.5). It never answers the customer itself.
- **Multi-agent RAG with parallel retrieval.** Policy questions go to three retriever sub-agents, one each for Returns, Shipping and Warranty. They search three separate Bedrock Knowledge Bases **at the same time**.
- **Shared state across agents.** Each agent's findings are saved to a DynamoDB workflow record. Version checks stop two updates from overwriting each other.
- **Business rules enforced in the agents.** Standard customers get a 30-day return window and Premium customers get 60 days. The refund agent checks the order's facts before it approves anything.
- **Enterprise guardrails.** Bedrock Guardrails filter harmful content, block or mask personal data, deny off-limits topics and filter profanity on both input and output.
- **Production deployment and observability.** The system is deployed with the AgentCore CLI (through CDK and CloudFormation). AgentCore Memory keeps session summaries, CloudWatch holds the logs, and every request is traced in X-Ray.

---

## Architecture

```mermaid
flowchart TD
    C([Customer]) --> G{{Bedrock Guardrail}}
    G --> O["OrchestratorAgent<br/>Claude Haiku 4.5 · routing only"]

    O -->|order facts| I["InventoryAgent<br/>orders & customer tier"]
    O -->|eligibility| R["RefundAgent<br/>30 / 60-day policy"]
    O -->|policy questions| P["PolicyAgent<br/>multi-agent RAG"]
    O -->|always last| M["CommunicationAgent<br/>final customer reply"]

    I --> DB[(DynamoDB<br/>Orders · Customers)]
    R --> DB

    P --> R1[Returns retriever]
    P --> R2[Shipping retriever]
    P --> R3[Warranty retriever]
    R1 --> K1[(Returns KB)]
    R2 --> K2[(Shipping KB)]
    R3 --> K3[(Warranty KB)]

    O <-.->|read / update| WS[(DynamoDB<br/>WorkflowState)]
    I -.-> WS
    R -.-> WS
    P -.-> WS
    M -.-> WS
```

The three retrievers run in parallel (`ThreadPoolExecutor`). The Knowledge Bases use **S3 Vectors** as their vector store and **Titan Text Embeddings V2** for embeddings.

### How requests are routed

| Request type | Route |
|---|---|
| Every request | `initialize_session` first, then **CommunicationAgent last** |
| Order status, return or refund | Inventory → Refund → Communication |
| Policy meaning (return windows, shipping rates, warranty terms) | Policy → Communication |
| Account questions ("am I Premium?") | Inventory → Communication (never Policy, which knows policy text but not customer data) |
| Maths (prices and discounts) | Communication only |

---

## Demo

These are three scenarios from a real run. The full transcript is in [`docs/sample_run.txt`](docs/sample_run.txt).

**1. A return request.** *"I want to return my wireless headphones from order ORD-27176"* (Premium customer)
> Inventory confirms the order is 12 days old and the customer is Premium. Refund applies the 60-day window, writes the return to the order record and issues a `RET-` reference. Communication confirms the approval and lists the next steps.

![Refund approved](docs/images/scenario1-refund-approved.png)

**2. A policy question.** *"What is the return policy for premium customers?"*
> The Policy agent runs three retrievers in parallel across the Returns, Shipping and Warranty KBs. It then writes a grounded answer: Premium customers get an extended **60-day** return window.

![Parallel policy retrieval](docs/images/scenario2-parallel-policy-rag.png)

**3. Arithmetic.** *"How much would 5 items at $29.99 be with a 10% discount?"*
> The orchestrator skips the data and policy agents and goes straight to Communication: 5 × $29.99 = $149.95, minus 10% = **$134.96**. The guardrail lets this through, because a calculation is not a pricing negotiation.

![Discount calculation](docs/images/scenario3-discount-math.png)

### Distributed trace: the X-Ray / CloudWatch Trace Map

The Trace Map shows the orchestrator connected to each worker agent and to the three Knowledge Base retrievals.

![X-Ray trace map](docs/images/trace-map.png)

---

## What I built

The course provided the AWS infrastructure template, the deployment and tracing helpers, and the test suite (see [Acknowledgements](#acknowledgements)). I designed and implemented the agent system and its AWS configuration:

| Area | What I implemented |
|---|---|
| **InventoryAgent** | Tools that look up orders (a composite-key `get_item`), a customer's tier and their order history (a `query` on the partition key) |
| **RefundAgent** | A tool that reads the inventory findings, a `get_current_date` tool (a model doesn't know today's date) and a refund tool that updates the order with a conditional write |
| **PolicyAgent** | Three retriever sub-agents plus `search_all_policies`, which fans the search out across three threads and gathers the results with `as_completed` |
| **CommunicationAgent** | Writes the reply from the whole workflow state, in a warm, professional tone |
| **OrchestratorAgent** | Five routing tools that read the shared state, call the worker and save its result, plus a system prompt that enforces the routing rules |
| **Guardrail** | Content, PII, denied-topic and profanity policies on the Standard tier, published as a numbered version |
| **Deployment** | Runtime environment and configuration through the AgentCore CLI |
| **Memory** | An AgentCore Memory resource with a session-summary strategy and 7-day event expiry |
| **Observability** | CloudWatch Logs at INFO level and X-Ray tracing at 100% sampling |
| **Knowledge Bases** | Three Bedrock KBs on S3 Vectors, each with its own index, ingested and synced |

### Engineering decisions and lessons learned

- **Retrieving in parallel instead of in sequence.** Searching the three KBs at the same time means a policy answer waits only for the slowest search, not all three added together.
- **One tool call at a time in the orchestrator.** The agent framework can run several tool calls at once. The refund decision depends on facts the inventory agent saves first, so the orchestrator's prompt requires one tool call at a time.
- **Clearing memory on reused agents.** Worker agents are built once and reused, and each keeps its conversation history. Clearing that history before each call stops one customer's details from carrying into the next request.
- **Safe database writes.** The refund update uses `ConditionExpression=attribute_exists(order_id)`, so it can never create an order that doesn't exist. It also handles `status`, which is a reserved word in DynamoDB.
- **Choosing a temperature for each role.** Routing and retrieval use 0.0 so they behave the same every time. Data lookups and refund decisions use 0.1, policy answers 0.2, and customer replies 0.3 so they read naturally.
- **Tuning the guardrail.** The "pricing negotiations" topic is defined as haggling or asking to change an advertised price, and it explicitly excludes calculations from a stated price and discount. This removed a false positive that blocked the maths scenario.
- **A PII false positive worth knowing about.** In one run, a random 8-character session ID was flagged as a US Social Security number, and the request was blocked. The lesson: **guardrails scan the whole prompt, including metadata.** A production fix would keep identifiers out of the text the guardrail checks, or give them a non-numeric format.

---

## Tech stack

| Layer | Technology |
|---|---|
| Agent framework | [Strands Agents SDK](https://strandsagents.com) |
| Models | Claude Haiku 4.5 (orchestrator) and Claude Sonnet 4.5 (workers) on Amazon Bedrock |
| Retrieval | Bedrock Knowledge Bases, S3 Vectors, Titan Text Embeddings V2 |
| Data and state | Amazon DynamoDB (Orders, Customers, WorkflowState) |
| Safety | Amazon Bedrock Guardrails (Standard tier) |
| Hosting | Amazon Bedrock AgentCore Runtime, deployed with the AgentCore CLI (CDK) |
| Memory | Amazon Bedrock AgentCore Memory |
| Observability | Amazon CloudWatch Logs, AWS X-Ray and CloudWatch Transaction Search |
| Infrastructure | AWS CloudFormation |

---

## Project structure

```
.
├── config.py                     # Resource names, resolved from CloudFormation exports and .env
├── .env.example                  # Template for your local settings
├── requirements.txt
├── src/
│   ├── agent_orchestrator.py     # ★ All five agents, the guardrail, deployment, memory and observability
│   ├── bedrock_kb_retrieval.py   # Knowledge Base retrieval helper
│   ├── agent_observability.py    # X-Ray tracing and CloudWatch logging helpers
│   ├── agent_utils.py            # Shared utilities
│   └── agentcore_cli.py          # Wrapper around the AgentCore CLI
├── infrastructure/
│   ├── starter_stack.yaml        # CloudFormation: DynamoDB tables, S3 buckets, IAM, log group
│   └── seed_data.py              # Sample customers, orders and policy documents
├── tests/
│   └── test_agent.py             # Automated checks for every component
└── docs/
    ├── sample_run.txt            # Full transcript of the three demo scenarios
    └── images/                   # Screenshots
```

---

## Running it yourself

**Prerequisites:**
- An AWS account with Bedrock model access to Claude Haiku 4.5, Claude Sonnet 4.5 and Titan Text Embeddings V2, in `us-east-1`
- Python 3.12
- The AWS CLI v2
- Node.js 20 or later
- [uv](https://docs.astral.sh/uv/)

```bash
# 1. Install the dependencies
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
npm install -g @aws/agentcore@0.30.0

# 2. Create the infrastructure and load the sample data
aws cloudformation deploy --template-file infrastructure/starter_stack.yaml \
    --stack-name udacity-agentcore --capabilities CAPABILITY_NAMED_IAM
python infrastructure/seed_data.py

# 3. Create the three Knowledge Bases in the Bedrock console
#    (S3 Vectors, Titan Text Embeddings V2, prefixes policies/returns|shipping|warranty/),
#    sync each one, then copy the IDs into .env
cp .env.example .env
python config.py                         # check that every resource resolves

# 4. Run it locally
python src/agent_orchestrator.py test    # the three demo scenarios, traced to X-Ray
python src/agent_orchestrator.py chat    # an interactive chat as a sample customer

# 5. Deploy to AgentCore Runtime (guardrail, runtime, memory and observability)
python src/agent_orchestrator.py deploy
python src/agent_orchestrator.py invoke "What is the return policy for premium customers?"

# 6. Run the test suite
python tests/test_agent.py
```

> **Cost note:** Bedrock model calls, Knowledge Bases, AgentCore and DynamoDB are billed services. When you've finished, delete the Knowledge Bases, the AgentCore runtime and memory, the guardrail and the CloudFormation stack.

---

## Results

| Test area | Score |
|---|---|
| Agents and routing (Task 2) | 40 / 40 |
| Guardrail and runtime deployment (Task 3) | ✓ |
| Memory (Task 4) | ✓ |
| Knowledge Bases and parallel retrieval (Task 5) | 25 / 25 |
| Observability (Task 6) | ✓ |
| **Total** | **120 / 120** |

![Test score](docs/images/test-score-120.png)

<details>
<summary>Knowledge Base sync evidence</summary>

![Returns KB](docs/images/kb-returns-synced.png)
![Shipping KB](docs/images/kb-shipping-synced.png)
![Warranty KB](docs/images/kb-warranty-synced.png)

</details>

---

## Possible improvements

- **Count the return window from the delivery date.** The policy text says "from delivery", but this version counts from the order date to match the sample data.
- **Keep session and customer IDs out of the text the guardrail checks**, so they can't trigger PII false positives.
- **Stream responses to the customer** and add a web chat front end.
- **Expose the data tools as MCP tools through AgentCore Gateway**, so other agents could reuse them.
- **Add an evaluation set** (for example, a few dozen labelled questions) to measure routing accuracy and how well answers are grounded in the documents.

---

## Acknowledgements

I built this as the capstone project for Udacity's agentic AI on AWS course (*Project 3: Multi-Agent E-Commerce RAG System*). Udacity supplied the infrastructure template, sample data, deployment and tracing helpers, and the test suite. I implemented the agents, the tools, the prompts, the guardrail and the AWS configuration described above.

## Author

**Tunji Fagbemi**: Data Product Developer
[LinkedIn](www.linkedin.com/in/tunji-fagbemi) · [GitHub](https://github.com/tunji-dev)

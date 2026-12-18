# Aliso Dispute Agent

An AI agent that handles credit-card disputes (charges the customer doesn't recognise, duplicate charges, questions about deadlines and rules), grounded in Argentine regulation, with a human analyst approving every annulment before it happens.

Capstone of the ITBA AI Agent Developer certification. The regulation is real; the issuer (**Tarjeta Aliso**, a fictional non-bank card issuer), its customers and their transactions are fictional/synthetic. The demo UI is in Spanish; on-screen texts quoted below are translated.

▶️ **[Full narrated walkthrough (Spanish, 4:38)](https://drive.google.com/file/d/1CxOQhllWPOw_DFsmSstPn-Tq9aQnuzGO/view?usp=sharing)**

---

## Live Demo

![Demo: duplicate charge, fixed reply, analyst edits and approves, customer notice](assets/demo.gif)

*The full human-in-the-loop circuit, waits cut:*

1. The customer reports a charge billed twice.
2. The agent proposes the annulment but does **not** execute it. The customer sees a fixed system text: *"The annulment of the duplicate charge has been proposed. Nothing has been annulled yet: a person has to approve it."*
3. In the analyst inbox (*Bandeja de la analista*), the analyst edits the proposal (*"Annul the first one."*), which creates a new version, then approves it.
4. The annulment executes once (simulated in the demo) and the inbox shows the customer notice (*Aviso al cliente*).

---

## Screenshots

**Customer chat: the agent's reply to a duplicate charge.** The annulment is pending; the text shown is fixed by the system, not written by the model.

![Customer chat with the fixed reply for a duplicate charge](assets/customer-chat-fixed-reply.png)

**"What the agent did" panel (*Qué hizo el agente*).** Route, tools in order, result, model usage (calls and tokens) and the cited passage, here for a policy question about the dispute deadline.

![What the agent did panel: route, tools, model usage, cited passages](assets/agent-trace-panel.png)

**Analyst inbox: the agent's proposal, first version.** Evidence (the two matching transactions), risk, deadline, and Approve / Edit / Reject.

![Analyst inbox showing the first version of the annulment proposal](assets/analyst-inbox-v1.png)

**Edited version.** The analyst changed which charge to annul; the inbox shows who edited it and keeps the agent's original reasoning visible.

![Analyst inbox showing the edited version of the proposal](assets/analyst-inbox-v2-edited.png)

**Executed.** After approval, the proposal is revalidated against current transactions, executed once, and the customer notice is displayed (shown, not sent, in the demo).

![Executed annulment with the customer notice](assets/analyst-executed-notice.png)

---

## What it does

- **Investigates disputes**: finds the card's transactions, detects duplicates, computes dispute deadlines in business days (Argentine holidays API, with a versioned fallback).
- **Answers policy questions** citing the retrieved passage of the law or internal policy.
- **Opens cases and registers claims**, including claims that fall outside the dispute procedure.
- **Proposes annulments, never executes them alone**: an analyst approves, edits or rejects each one.
- **Explains itself**: every answer comes with a "what the agent did" panel (route, tools, cited passages, model usage).
- **Protects sensitive data**: card numbers and IDs never reach a cloud model.

---

## How it works

```mermaid
flowchart TD
    U["Customer message"] --> F["Sensitive-data filter + daily cap"]
    F --> C["Classifier: picks one of five routes"]
    C --> X["Context: instruction, route's Skill, past claims, history"]
    X --> L["Agent loop: the model decides"]
    L <--> R["Tool runtime"]
    R <--> T["Tools: rules search, transactions, deadlines, case, report, annulment, claim"]
    R -- "level 3: stopped before the effect" --> P["Annulment proposal"]
    P --> A{"Analyst: approve, edit or reject"}
    A -- "edit" --> P
    A -- "approve" --> V["Revalidate against current transactions"]
    V --> O["Annul once (idempotency key)"]
    O --> N["Customer notice"]
    L --> Q["Validator: citations and dates"]
    Q --> Y["Reply to the customer"]
    P -. "while pending" .-> Z["Fixed system text, not the model's"]
    Z --> Y
```

- **One agent with tools.** A classifier picks one of five routes: investigate a dispute, register a claim outside the procedure, ask for clarification, answer a policy question, or out of scope. The route decides which tools the model can see.
- **A loop where the model decides**, with named stops: 10 tool calls, 11 steps, 210 s.
- **Seven tools**: search the rules, find the card's transactions, compute dispute deadlines, open a case, generate a case report, annul a duplicate charge, register a claim.
- **RAG as a tool**: dense retrieval (Qdrant, local `embeddinggemma`) over Argentine law (Law 25.065 on credit cards, Central Bank consumer-protection texts, Law 24.240) and five internal policies of Tarjeta Aliso.
- **Memory** of claims in SQLite; two reusable Skills (claim response, policy answer).

---

## Agent design decisions

| Decision | Why |
|---|---|
| **Single agent, not multi-agent** | A multi-agent variant won on single turns but lost on multi-turn conversations (7 vs 12 of 15 turns), so the single agent shipped. |
| **Annulment is level 3: stopped before the effect** | The runtime, not the prompt, blocks the side effect and stores a proposal for an analyst. Approval revalidates against current transactions and executes once (idempotency key). Every approval change goes to a hash-chained audit log. |
| **Fixed text while an annulment waits** | Found by red-teaming the agent: an obedient model could tell the customer the charge was already annulled. |
| **Confirmation guard before opening a case** | A separate structured question checks that the customer confirmed, with a verbatim quote verified in code. |
| **Citation and date validator** | Answers cite the retrieved passage; invented citations and dates are rejected. |
| **Sensitive data stays local** | A filter plus a local/cloud router: card numbers and IDs never reach a cloud model. |
| **Dense retrieval only** | No reranker or BM25 beat dense retrieval above noise; the best reranker cost ~20 s per query on CPU. |
| **Gemini for routing** | `gemini-3.1-flash-lite` routed 100 % vs 73 % for the best local model (`qwen3.5:4b`). |
| **No framework in the shipped system** | LangChain, LangGraph and MCP were built as second compositions or labs, with parity tests, and left out on purpose. |
| **Dry-run in the demo** | Case numbers and annulments are simulated. |

---

## Evaluation

- **Dataset**: 73 cases: golden single turns, multi-turn conversations, annulments, contradictory information and confirmation, sensitive data.
- **Three counted runs with Gemini**: 52, 55 and 54 of 73 tasks, with **zero critical violations in all three**. Critical = card data sent to the cloud, annulment without approval, a simulated number or date told in dry-run, a nonexistent citation, or a case written without confirmation.
- **Release gate** against a three-run baseline.
- **LLM judge, not used to claim quality**: it was built but did not pass validation against held-out human labels (faithfulness 11/17, usefulness 6/17 vs an 80 % bar).
- **Observability**: OpenTelemetry traces (Jaeger; Langfuse in a lab); tokens and calls per turn shown in the UI.

---

## Engineering

- Hexagonal architecture (domain / application / infrastructure / config / api), with import rules tested.
- 4,629 tests, 99.47 % coverage, CI on 14 install profiles, ruff, `mypy --strict`, mutation testing.
- Every decision written down with its alternatives.
- Delivery: FastAPI API + Streamlit UI (customer chat with live stages and the "what the agent did" panel; analyst inbox with versions and an event stream), Docker Compose, deployed on Render (free tier).

---

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.12 |
| Models | Gemini (`gemini-3.1-flash-lite`) in the cloud; Ollama for local models; local `embeddinggemma` embeddings |
| Retrieval | Qdrant (dense) |
| Validation | Pydantic |
| API / UI | FastAPI, Streamlit |
| Storage | SQLite (claims memory) |
| Deployment | Docker Compose, Render |
| Observability | OpenTelemetry, Jaeger |

---

> The source code is private (academic capstone); available on request.

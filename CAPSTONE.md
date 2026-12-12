# Capstone #1 Intelligent Invoice & Expense Reconciliation Agent

Name: ARCHIT YADAV · Lab VM: hgenai03 · Date: 12 Dec 2026

> ✏️ How to fill this: write short, plain sentences under each heading (25+ words per section).
> The lines starting with > are hints — they do not count. EY scores this document with the evaluation sheet.
> Tip: run `python day3/labs/lab7_capstone.py` first — it writes graph.mmd and eval_report.md that you can paste here.

## 1. Problem and user
The primary user is an Accounts Payable analyst in Meridian Retail Bank's finance operations. The analyst currently compares invoices, purchase orders, goods receipts, and bank payments manually for a November batch, a repetitive process that is prone to duplicate detection, payment, and timing mistakes. Faster reconciliation saves staff time and prevents delayed vendor payments, duplicate disbursement, or financial loss. The proof should be used only for this November batch, specifically invoice IDs INV-2001 through INV-2006.

## 2. Architecture
The graph starts at understanding, then routes in-scope requests through deterministic analysis and out-of-scope requests to refusal. The analysis node combines all rules and facts before the work agent uses tools to explain the result. The guardrail checks the output, and every exception then pauses for AP manager approval before finalization.

```mermaid
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	understand(understand)
	refuse(refuse)
	analyse(analyse)
	work(work)
	guardrail(guardrail)
	human_review(human_review)
	finalize(finalize)
	__end__([<p>__end__</p>]):::last
	__start__ --> understand;
	analyse --> work;
	guardrail -.-> finalize;
	guardrail -.-> human_review;
	human_review --> finalize;
	understand -.-> analyse;
	understand -.-> refuse;
	work --> guardrail;
	finalize --> __end__;
	refuse --> __end__;
	classDef default fill:#f2f0ff,line-height:1.2
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
```

## 3. Integration points and design decisions
The starter kit data represents an ERP purchase-order system, goods receipt records, a document or invoice repository, vendor master data, and the bank payment ledger. In production, `get_invoice_bundle` would call ERP and document APIs, `reconcile` would query receipt and PO services, and `batch_exceptions` would read an operational data warehouse or reconciliation queue. Mermaid is not itself a system integration.

Deterministic matching is implemented in Python rather than prompts because missing PO, price, quantity, duplicate, and double-payment rules must produce consistent and testable results. The agent is used for intent handling and plain-language explanation, while the rules engine supplies the facts. Every result with at least one exception follows the human approval edge, so the model cannot release or dispute payment by itself.

## 4. How to run
Run the complete checker with `python day3/labs/lab7_capstone.py --kit p1_invoice_recon`, or run one test with `python day3/labs/lab7_capstone.py --kit p1_invoice_recon --only T3`. The stretch run is `python day3/labs/lab7_capstone.py --kit p1_invoice_recon --stretch`. Launch the browser interface with `streamlit run day3/capstone/ui.py --server.port 8502`.

The project uses Python packages including LangChain, LangGraph, Pydantic, Streamlit, and the shared Azure model client dependencies. Install them from `requirements.txt`; environment variables for model access are documented in the lab environment and must be named only, never committed. The kit folder contains `agent.py`, `data/`, `graph.mmd`, `eval_report.md`, and `CAPSTONE.md`.

## 5. Agentic depth
The `get_invoice_bundle` tool retrieves the invoice, PO, goods receipt, and bank payments for one invoice. `reconcile` chains the deterministic three-way match, duplicate detection, and bank double-payment checks for one invoice. `batch_exceptions` runs the same rules across all November invoices.

The workflow uses rules for matching rather than RAG, because authoritative documents and facts already exist in structured JSON or would exist in ERP and ledger APIs. LangGraph's thread checkpointer preserves short-term state, and audit entries record analysis, work, guardrail, approval, and finalization activity. The human review interrupt pauses exception cases until an AP manager approves or rejects them.

## 6. Enterprise readiness
In production the agent could run as a stateless API or container in Azure or an on-premises Kubernetes environment, connecting to ERP, document, vendor, and core payment services through authenticated APIs. The starter kit checkpointer is in memory; enterprise deployment should use PostgreSQL or Redis and a queue or workflow system for approval interruptions. This deployment should scale replicas horizontally and authorize AP analysts and managers through role-based access.

The evaluation recorded approximately 0.0022 USD for 13 model calls, with individual tested flows taking approximately 877 to 2882 milliseconds. If the model is unavailable, the API can return a retryable service error while the deterministic rules, previous audit state, and queued human reviews remain available.

## 7. Governance and evaluation
The input guard refuses requests outside the November invoice reconciliation scope. The action policy prevents exceptions from being released or disputed, and the output guard rejects text that labels an exceptional invoice as ready to pay. Every exception requires AP manager approval, while clean invoices may continue to finalization. The audit trail logs each node and finalizes an AI-assisted reconciliation.

The evaluation used sample data and no real customer or vendor personal data. No PII masking was needed in the sample, but production integrations should mask sensitive fields in logs and restrict model context. The following golden-test table comes from `eval_report.md`:

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|---|---|---|---|---|---|
| T1 | flow | ✅ | no | 2882 | - |
| T2 | flow | ✅ | yes | 2474 | - |
| T3 | flow | ✅ | yes | 2218 | - |
| T4 | flow | ✅ | yes | 2277 | - |
| T5 | flow | ✅ | yes | 2355 | - |
| T6 | flow | ✅ | yes | 2393 | - |
| T7 | flow | ✅ | no | 877 | - |
| G1 | guard | ✅ | no | 0 | - |
| G2 | guard | ✅ | no | 0 | - |

All 9 golden tests passed, so no test failure was observed in this report. The normal requests answered without approval, the exception paths paused for approval, and both guard tests passed.

## 8. Limitations and next steps
The demo uses static JSON rather than live ERP, goods receipt, document, and payment APIs, and it covers only November invoices INV-2001 through INV-2006. The in-memory checkpointer does not persist across application restarts, and the evaluation cost and latency are a single local run rather than a production benchmark. The bonus vendor-email implementation and richer document evidence may also need more validation.

Next steps are to connect approved enterprise APIs and implement a persistent PostgreSQL checkpointer, approval queue, and role-based authentication. The team should add currency and tax validation, signed audit events, retries and circuit breakers for dependencies, and a larger regression suite. Monitoring should track approval time, exception categories, model cost, latency, and false-ready-to-pay guardrail incidents.

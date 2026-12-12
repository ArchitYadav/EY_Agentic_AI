# Evaluation report — Capstone #1 Invoice & Expense Reconciliation Agent
Run 12 Dec 2026 11:52 · model calls 13 · tokens 3790 · ≈ 0.0022 USD

**Golden tests: 9/9 passed**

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

Graph: 7 nodes (understand, refuse, analyse, work, guardrail, human_review, finalize), 4 conditional edges. Tools: get_invoice_bundle, reconcile, batch_exceptions.
Diagram: graph.mmd (Mermaid).

Limitations seen in this run: (write 2-3 lines here before you present)

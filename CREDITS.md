# Credits

| Source | Methodology | License | Use in this repo |
|---|---|---|---|
| [ei2](https://facta.dev/products/ei2) (`aap-robustness` package) | Agentic Architectural Patterns — Full Reference, Ch. 7 robustness and fault-tolerance patterns (watchdog timeout, adaptive retry, auto-healing with leases, incremental checkpointing, rate-limited invocation, fallback, execution-envelope isolation), plus the sibling `gar-component-spine` package's test that failures must stay bounded, observable, and recoverable | MIT | [`.claude/agents/backend/robustness-reviewer.md`](.claude/agents/backend/robustness-reviewer.md) |

Facta-Dev customized that methodology — not a text copy: the check tiers, the
maturity ladder, the "state plainly which failure modes remain unbounded"
obligation, and the theatrical red flags are kept; ei2 plumbing (commands,
router, business guardrails) is dropped; every pattern is re-anchored to this
pack's Node.js + TypeScript contract (`PLAYBOOK_NODEJS.md` §5–§11, §14 —
`AbortController`-owned loops, `SKIP LOCKED` claims, capped backoff with jitter,
the `email_jobs` outbox lease and dead-letter, config that fails closed).

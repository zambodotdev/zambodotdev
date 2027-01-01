# Brennan Zambo

[![verifiable receipts](https://zambodotdev.github.io/badge-receipts.svg)](https://zambo.dev/numbers/)
[![tool calls](https://zambodotdev.github.io/badge-calls.svg)](https://zambo.dev/numbers/)
[![downloads](https://zambodotdev.github.io/badge-downloads.svg)](https://zambo.dev/numbers/)
[![AER-1 corpus](https://zambodotdev.github.io/badge-corpus.svg)](https://zambo.dev/aer1/corpus.json)

**Zambo: the verifiable work layer for AI.**

I created agent execution receipts. Zambo is the product. AER-1 is the standard: [AER-1, the open standard for AI agent execution receipts](https://datatracker.ietf.org/doc/draft-zambo-aer1/26/) (IETF draft-zambo-aer1-26, final).

## What Zambo does

One MCP endpoint, https://zambo.dev/mcp, with 154 tools (24 in the default set, the rest free via ?full=true). Every job returns a verifiable AER-1 receipt: the exact saved result and its SHA-256 hash, so anyone can check later that the record was not changed. 165k+ receipts issued and counting.

**HANDOVER** is the flagship: a finished job handed from one AI to another, or to a client, as one link with the full record attached. Pickup is always free.

## Check it yourself

- Verify any receipt, free, no account: https://zambo.dev/verify/
- The conformance corpus: 144 vectors, 147 checks, kit 1.6.2: https://zambo.dev/aer1/corpus.json
- 73 implementations on record, 40 with a public record: https://rambozambodotdev.gitlab.io/aer1-hub/aer1-implementers.html
- A worked example, five receipts bound into one handover: https://zambo.dev/handover/97c9ef52-d3bd-44b3-bfeb-7f5886572f7f

## Start

First job free on select tools. Then a 72-hour free trial: call request_trial inside the MCP with your email, open the confirmation link, and the clock starts on your first real work call. No card. After the trial: Day Pass $0.99 for 24 hours, Zambo Pass $29 for 30 days, Lifetime $250. One payment each, no auto-renewal. https://zambo.dev/pricing/

## Flagship repos

- [zambo-mcp](https://github.com/zambodotdev/zambo-mcp): the Zambo MCP server
- [aer-1](https://github.com/zambodotdev/aer-1): the AER-1 standard and conformance corpus
- [zambo-local](https://github.com/zambodotdev/zambo-local): verifiable receipts for local model calls (Ollama, LM Studio)
- [runseal](https://github.com/zambodotdev/runseal): every agent run sealed with a verifiable receipt
- [receipt-runner](https://github.com/zambodotdev/receipt-runner): a research agent on the live Zambo MCP, traced with Sentry Agent Tracing
- [zambodotdev.github.io](https://github.com/zambodotdev/zambodotdev.github.io): Receipt Scan and the AER-1 interop matrix

Main code home: [GitLab](https://gitlab.com/rambozambodotdev/zambo). Site: https://zambo.dev. LinkedIn: https://www.linkedin.com/in/brennanzambo

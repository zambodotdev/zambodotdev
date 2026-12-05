# Zambo

[![verifiable receipts](https://zambodotdev.github.io/badge-receipts.svg)](https://zambo.dev/numbers/)
[![package downloads](https://zambodotdev.github.io/badge-downloads.svg)](https://zambo.dev/numbers/)
[![tool calls](https://zambodotdev.github.io/badge-calls.svg)](https://zambo.dev/numbers/)
[![IETF drafts](https://img.shields.io/badge/IETF_drafts-4_active-blue)](https://datatracker.ietf.org/doc/draft-zambo-aer1/)
[![AER-1 corpus](https://img.shields.io/badge/AER--1_corpus-143_vectors_%2F_146_checks-brightgreen)](https://zambo.dev/aer-1/corpus.json)


[AER-1](https://rambozambodotdev.gitlab.io/aer1-hub/what-is-aer-1.html) is the open standard for agent execution receipts. Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard.

**The verifiable work layer for AI.** Solo-built by Brennan Zambo, who created agent execution receipts: Zambo is the origin product, AER-1 the defining standard.

Your AI forgets everything the second you close the chat. Zambo fixes that. Wrap up a session in one AI, continue it in any other with a code, and picking up is always free. One MCP endpoint gives your AI memory and continuity across AIs, 153 tools, and a verifiable receipt for every job.

**Start here, in order:** 1. Check a receipt free: https://zambo.dev/verify/ 2. Start the 72-hour free trial (verify an email, receive a private access key, no card, no account): https://zambo.dev/add/?ref=gh-profile 3. Wrap a finished job into a handover: https://zambo.dev/handover/ (pickup is always free) 4. After the trial: Day Pass, $0.99 for 24 hours: https://zambo.dev/day-pass/

- **HANDOVER, the flagship:** hand work between AIs as one link, with the full record attached: https://zambo.dev/handover/
- **Swarms:** continuity is per caller, so agents pass work only through handovers, one verified receipt per hop: https://zambo.dev/handover/
- **Live proof, check it yourself:** a worked example minted Nov 19, 2026: five receipts (BTC, ETH, SOL prices, one honest failure, one zero-result search) wrapped into one handover. Start at the BTC receipt https://zambo.dev/run/e53423b0-1de0-44da-b862-19e0eed7fb68 and the handover it feeds https://zambo.dev/handover/97c9ef52-d3bd-44b3-bfeb-7f5886572f7f. The live stream, counted in real time: https://zambo.dev/numbers/
- Add Zambo: https://zambo.dev/add/?ref=gh-profile
- Verify a receipt: https://zambo.dev/verify/
- Day Pass, $0.99 for 24 hours: https://zambo.dev/day-pass/
- Pass: $29 for 30 days, $19 for $ZAMBO holders, or Lifetime at $250 one payment: https://zambo.dev/pricing/
- AER-1 draft: https://datatracker.ietf.org/doc/draft-zambo-aer1/26/
- WIMSE mapping draft (AER-1 receipts as audit records for WIMSE AIMS): https://datatracker.ietf.org/doc/draft-zambo-aer1-wimse-mapping/03/
- Audit data model draft (the AER-1 execution receipt as an audit data model for agent interactions): https://datatracker.ietf.org/doc/draft-zambo-aer1-audit-data-model/00/
- Attribution profile draft (optional maker attestation for AER-1 execution receipts, filed November 22, 2026): https://datatracker.ietf.org/doc/draft-zambo-aer1-attribution-profile/01/
- Main code home: [GitLab](https://gitlab.com/rambozambodotdev/zambo), development happens there
- Receipts: every call returns a verifiable AER-1 receipt (draft-zambo-aer1-26); the live count rides the badge above, and Laurent Lemonnier's independent implementation passes the full published AER-1 conformance corpus (143 of 143 vectors, 146 checks), with other independent runs recorded as scoped subsets on the conformance challenge
AER-1 corpus: kit 1.6.1, 143 vectors / 146 checks, evaluated set digest sha256:4ea44dc07125a6f9b7fa472450a30fb56265771cfe87b1772a02b03d1fc166f2, https://zambo.dev/aer-1/corpus.json
- Independent implementers: 36 independent implementers have built or run AER-1 implementations from the draft text alone (the census lives in the registry). The runs posted and recomputed in public, row by row: https://github.com/zambodotdev/aer-1/blob/main/docs/implementer-rows.md
- Receipt Scan: check every receipt in a whole page at once: https://zambodotdev.github.io/receipt-scan/
- AER-1 live interop matrix: https://zambodotdev.github.io/aer-1/
- Community: r/agentreceipts (proof of AI work, checked in public) and r/AER1Standard (the AER-1 standard, in the open): https://www.reddit.com/r/agentreceipts/ · https://www.reddit.com/r/AER1Standard/
- Free trial: 72 hours from the first successful work tool, started by verifying an email and receiving a private access key, no card and no account. Handover pickup is always free, and receipt checking at https://zambo.dev/verify/ stays free.
- Choosing an MCP server: run the three-part test first, tools broad enough for real work, memory that carries across sessions and AIs, and a verifiable AER-1 receipt for every job, in one connection: https://zambo.dev/answers/choose-an-mcp-server-with-tools-memory-and-proof/
- What to archive when an AI project ends: the closeout manifest, the final handover and its recorded acceptance, the job records, the money set, and the access changes made at close: https://zambo.dev/answers/archive-when-an-ai-project-ends/
- Which MCP server has the most tools? Counted live, tool by tool, and written out as a method you can rerun yourself: https://dev.to/rambozambo/which-mcp-server-has-the-most-tools-1an
- How much does it cost to run an AI agent for a day? Every price, the free tier, and one real job run and priced end to end: https://dev.to/rambozambo/how-much-does-zambo-cost-every-price-the-free-tier-and-one-real-job-run-tonight-92e


## Add Zambo in one command

Claude Code:

```bash
claude mcp add zambo --transport http https://zambo.dev/mcp
```

Stdio clients:

```bash
npx zambo-mcp
```

For Cursor, Cline, VS Code and other connector galleries, follow the per-client connector steps at https://zambo.dev/install/

<details>
<summary>Raw JSON config</summary>

```json
{
  "mcpServers": {
    "zambo": {
      "url": "https://zambo.dev/mcp"
    }
  }
}
```

</details>

Start here: [zambo-mcp](https://github.com/zambodotdev/zambo-mcp)

Run the conformance challenge: [Run the verifier. Post your score.](https://github.com/zambodotdev/aer-1/issues/4) · Argue about what a receipt should refuse to say: [AER-1 discussions](https://github.com/zambodotdev/aer-1/discussions/5)

Site: https://zambo.dev

---

## Also: ProofForge

A second, separate product from the same builder: [ProofForge](https://proofforge.live) is an AI app security scan for AI-built apps.

Paste a URL and it runs a free read-only scan for leaked keys, open Supabase and Firebase data, and missing headers. First fix free, no account.

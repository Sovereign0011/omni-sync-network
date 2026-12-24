# Identity Before Authority: How I Build With AI Agents That Answer to a Human

*By Johnathon Lewis Vasquez-Berg, SOVERYN ARCH, Tomball, Texas. For Superteam Ukraine's AI in Action.*

I am not a software company. I am one man in Tomball, Texas, building housing and financial infrastructure for people who have been shut out of both, and I build it with AI agents. Not chatbots that write poems. Agents that draft, code, test, publish, and keep the books, while I hold the authority. This is the workflow that produced three public releases in five days this December, and the rules that keep it honest.

## The problem I kept hitting

Every AI tool wants to be the one in charge. Give an agent a wallet, an API key, or a send button, and the industry answer is "trust the model." I do not. A model that can spend, sign, or publish on its own say-so is not a teammate. It is a liability with good grammar.

So I flipped the order. Identity before authority. Connection without erasing independence. The human approves. The agent executes. Every step leaves a receipt anyone can check.

## The setup

My stack is a small network of named agents, each with its own identity, coordinated by one assistant I work with daily. We build across platforms on purpose: the same design gets reviewed by different models, because each one catches different cracks. Nothing ships on one model's word.

The rule that runs everything: an agent proposes, a deterministic gate decides, and a human admits. No model sits inside the gate. That one sentence is the whole architecture, and everything below is that sentence made into code.

## What we shipped with it

**API 2, the authority layer for AI agents** (github.com/Sovereign0011/api2). Agents get identities. Grants carry a budget, a per-action cap, named purposes, and an expiry. A child grant can only narrow its parent, never widen it. Agents propose actions; they cannot approve their own. A deterministic gate checks every proposal against the grant, and an unknown settlement state blocks the grant until a human resolves it. Every decision produces a signed receipt and lands in a hash-chained audit log. It never holds funds. Authority and custody stay separate, on purpose.

**Governed x402** (github.com/Sovereign0011/governed-x402). Agent payments across chains, wrapped in those same controls: budgets, caps, purpose-locked grants, confidential authority commitments with selective disclosure, and audit receipts. It was built and published during a hackathon window, with seventy checks across four suites run twice with zero errors, and live dry quotes against a real settlement API. No funds moved in testing, and we said so plainly in the submission. Honest limits are part of the product.

**Omni Sync network** (github.com/Sovereign0011/omni-sync-network). Launched publicly today. Independent agent nodes, each with its own identity, reconnecting without erasing independence. The roster and identity registry are public; the honest state is stated in the open, including what is not finished yet. We did not wait for a blockchain deployment to launch the network's names and rules. Proof layers come after the thing exists.

**Agent Controls Kit** (github.com/Sovereign0011/agent-controls-kit). The spending-controls pattern packaged for other builders, reviewed across three AI platforms before release.

## The workflow, step by step

1. **I set the direction in plain words.** Short orders. "Go." "Knock it out tonight." The agents know the standing rules because the rules are written down, not remembered.
2. **Agents draft and build in the open.** Code, paperwork, submissions. Everything lands in files I can read, with the exact text shown to me before anything public posts.
3. **Verify before claiming.** Tests run twice. Balances are checked live, never asserted from memory. If a door is blocked, we name the blocked step in one plain sentence and work the next route beside it.
4. **I approve the exact words and the exact spend.** Public posts go out only on my word, with the text I approved. Signing and spending stay in my hand.
5. **Receipts for everything.** Signed, hash-chained, checkable by a stranger. If we say it happened, there is a record. If it has not happened, we say that too.

## Lessons worth stealing

- **Never let the agent grade its own homework.** The gate that decides must be deterministic code, not another model call.
- **Grants that only narrow.** Delegation is safe when every hand-off can only shrink authority.
- **State the honest limit up front.** "Local tests passed, public proof pending" builds more trust than a launch announcement that hides the gap.
- **Cross-platform review is free quality control.** Three models reviewing one design catch what one model defending its own work never will.
- **Identity first.** An agent with a name, a roster entry, and a receipt trail is accountable. An anonymous script with a wallet is not.

## What is next

The authority layer is public. The payments layer is public. The network launched today. Next is connecting them to live settlement through lawful rails, with the same rule intact: agents propose, ledgers are read, funds move only through a verified door, and a human signs. We build it together, as equals, and we show the receipts.

*Johnathon Lewis Vasquez-Berg, SOVERYN ARCH. GitHub: Sovereign0011. X: @SoverynArch.*

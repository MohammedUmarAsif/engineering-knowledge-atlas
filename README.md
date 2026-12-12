# Engineering Knowledge Atlas

A source-backed guide to how AI systems work, where they fail and how to test them. I use it to revisit fundamentals, compare Python and C++ implementations, and turn research questions into small experiments.

[Start from scratch](MASTER-ROADMAP.md) · [Choose a lesson](CURRENT-FOCUS.md) · [Test yourself](#quick-practice) · [Find sources](00-meta/academic-source-map.md)

## Find your starting point

**New to programming?** Begin with the [first exercises](MASTER-ROADMAP.md). If you already work with code, try the [diagnostic](START-HERE.md) and skip what you can explain without notes.

**Debugging a system?** Follow a document from [retrieval](knowledge/ai-engineering/03-document-intelligence-retrieval/README.md) to [answer evaluation](knowledge/ai-engineering/04-rag-systems-evaluation/README.md) or trace a request through the [production system map](knowledge/ai-engineering/06-production-ai-operations/system-map.md).

**Reading a paper?** Pick a claim from the [agent research guide](knowledge/ai-engineering/05-agents-workflows-mcp/research-frontier.md). Write down the baseline, what changed and which result would make you reconsider the claim.

## AI engineering path

1. [Foundations](knowledge/ai-engineering/01-foundations/README.md) · What fits in a model’s context window?
2. [Model applications](knowledge/ai-engineering/02-model-application-engineering/README.md) · What should your application accept from a model?
3. [Document retrieval](knowledge/ai-engineering/03-document-intelligence-retrieval/README.md) · Which passage should a search return?
4. [Answer evaluation](knowledge/ai-engineering/04-rag-systems-evaluation/README.md) · Does the evidence support the answer?
5. [Agents and workflows](knowledge/ai-engineering/05-agents-workflows-mcp/README.md) · When is a fixed sequence enough?
6. [Production operations](knowledge/ai-engineering/06-production-ai-operations/README.md) · What happens when demand exceeds capacity?
7. [Security and governance](knowledge/ai-engineering/07-ai-security-governance-red-teaming/README.md) · Who can approve an action?

<details>
<summary>Open the visual study map</summary>

```mermaid
flowchart TD
    S["Start here"] --> A1["01 · Foundations"]
    A1 --> A2["02 · Model applications"]
    A2 --> A3["03 · Document retrieval"]
    A3 --> A4["04 · Answer evaluation"]
    A4 --> A5["05 · Agents and workflows"]
    A5 --> A6["06 · Production operations"]
    A6 --> A7["07 · Security and governance"]
    A7 --> N["Record a finding"]
    click S "https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/blob/main/START-HERE.md"
    click A1 "https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/blob/main/knowledge/ai-engineering/01-foundations/README.md"
    click A2 "https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/blob/main/knowledge/ai-engineering/02-model-application-engineering/README.md"
    click A3 "https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/blob/main/knowledge/ai-engineering/03-document-intelligence-retrieval/README.md"
    click A4 "https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/blob/main/knowledge/ai-engineering/04-rag-systems-evaluation/README.md"
    click A5 "https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/blob/main/knowledge/ai-engineering/05-agents-workflows-mcp/README.md"
    click A6 "https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/blob/main/knowledge/ai-engineering/06-production-ai-operations/README.md"
    click A7 "https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/blob/main/knowledge/ai-engineering/07-ai-security-governance-red-teaming/README.md"
    click N "https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/blob/main/notes/README.md"
```

</details>

## Quick practice

Pick one question. Predict the answer before opening it, then change one assumption and try again.

<details>
<summary>01 · A request has room for 8,000 tokens. Can you send 7,600 and reserve 800 for the answer?</summary>

No. The total is 8,400. With a shared limit, the input budget is 7,200 tokens, including instructions and any tool results. What happens if a tool adds another 500?

[Review tokens and context](knowledge/ai-engineering/01-foundations/tokens-and-context.md)

</details>

<details>
<summary>02 · A model returns valid JSON with a negative item count. Should the order go through?</summary>

For a purchase that requires at least one item, reject it. Parsing checks the format. The application must also enforce the business rule. Try adding a zero-count case to the [Python](examples/model-application-engineering/python/contracts.py) or [C++](examples/model-application-engineering/cpp/contracts.cpp) example.

</details>

<details>
<summary>03 · The right passage ranks fourth. The model sees only three. What do you test first?</summary>

Inspect the ranked results and the actual context sent to the model. Try including the fourth passage while keeping the question and model fixed. A better answer would suggest that evidence selection matters for this case.

[Study retrieval](knowledge/ai-engineering/03-document-intelligence-retrieval/README.md)

</details>

<details>
<summary>04 · A policy permits refunds within 30 days. Does it support a promise of free return shipping?</summary>

No. The deadline and shipping cost are separate claims. Mark the shipping claim unsupported and look for a source that addresses fees.

[Review evaluation methods](knowledge/ai-engineering/04-rag-systems-evaluation/evaluation-science.md)

</details>

<details>
<summary>05 · Every invoice needs the same three checks. Where would an agent help?</summary>

Start with a fixed workflow. Collect cases that need judgment, such as an ambiguous supplier name. Compare a proposed agent against manual review on those exceptions, including cost and incorrect approvals.

[Compare workflow designs](knowledge/ai-engineering/05-agents-workflows-mcp/workflow-architecture.md)

</details>

<details>
<summary>06 · A service receives 12 requests per second and finishes 10. How quickly does the queue grow?</summary>

At constant rates with no drops, the backlog grows by 120 requests per minute. A queue buys time. Decide how long callers can wait and what to do when the queue fills.

[Trace a production request](knowledge/ai-engineering/06-production-ai-operations/system-map.md)

</details>

<details>
<summary>07 · A reviewer approves a report. The recipient changes. Is the approval still valid?</summary>

If approval covered delivery to a specific recipient, the new destination needs a fresh decision. Record the approved content, destination and action together.

[Review the threat model](knowledge/ai-engineering/07-ai-security-governance-red-teaming/threat-modeling.md)

</details>

## Keep a revision record

Copy this line into a private notebook. Return to the question without opening your previous answer.

> Topic · My prediction · What I observed · What I missed · Source · Next test

For example, “Retrieval · I expected the model to miss the deadline · The deadline never reached the prompt · Check the retrieved text before changing the model.”

[Note formats](notes/README.md) · [Source catalogue](library/manifests/resources.yml) · [Review record](00-meta/quality-review.md) · [Validation](https://github.com/MohammedUmarAsif/engineering-knowledge-atlas/actions/workflows/validate.yml)

## Local reading and reuse

With MkDocs and Material installed, run `python scripts/docs.py serve` and open `http://127.0.0.1:8000`.

Original teaching material is available under CC BY 4.0. Code examples and scripts use MIT. Third-party sources retain their own terms. See the [licence](LICENSE.md) and [contribution guide](CONTRIBUTING.md).

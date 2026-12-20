![MDBO, LIFE Technology’s deterministic orchestration architecture](assets/mdbo-banner.png)

# MDBO

**From an approved request to a result you can verify.**

**Modular Deterministic Branching Orchestration** is LIFE Technology’s shared architecture for turning a request into authorized work and a verified result. A product such as Start, drbt, or GRID receives an objective, selects the capabilities needed to fulfill it, and returns evidence tied to the original request.

*CLI agents are the pit stop crew to the Formula race drivers of MDBO.*

The supervising agent supplies the objective, scope, and acceptance criteria. The owning wizard performs the work through its documented entry point. If the wizard returns a partial result, the supervisor retains the objective and coordinates the remaining authorized work. The governing specification is [MDBO.md](MDBO.md).

## Data intake → output generation

```text
Receive the request, authorized scope, and acceptance criteria
  ↓
Resolve the target and required evidence
  ↓
Select a sufficient capability from the product’s Capability Map
  ↓
Resolve an eligible implementation (a Realization)
  ↓
Execute through the product → verify the requested outcome → return receipts
```

Routing depends on the request, the pinned Map and registry state, and the available evidence. A workflow can combine multiple capabilities. For each required operation, the wizard selects a single eligible Realization. Ambiguous selection remains unresolved until evidence distinguishes the candidates.

| What the wizard finds | How the request proceeds |
|---|---|
| A sufficient capability and one eligible Realization | Execute within the approved scope. |
| A defined capability with no implementation | Use `selfGrow` to produce a candidate. Validate and register it, recheck eligibility, and run it against the original request. |
| Missing evidence | Consult the declared evidence provider within its bounds. Resume selection when the evidence is sufficient. |
| A genuine gap in the product Map | Propose the definition to the responsible Map authority. After approval and validation, resume the request against the revised Map. Reserved positions stay unavailable. |

## What the architecture keeps track of

- **Capability Map** — defines what each capability means. Products specialize seven shared skill classes: Entities & Artifacts, Structure & Relationships, Specification & Rules, Interfaces & Exchange, Execution & Behavior, Condition & Integrity, and Lifecycle & Transitions.
- **Realization Registry** — records implementations and their lifecycle. Execution depends on registration, compatibility, authorization, and current eligibility.
- **Registered Knowledge Graph** — preserves source identities, relationships, and provenance so products can reuse prior findings and revalidate them when relevant inputs change.
- **VALORIE** — evaluates evidence against the acceptance criteria for each obligation. The receipt identifies what was attempted, what happened, and what remains open.

## A request in practice

Suppose drbt receives a request to publish an approved plugin. The request identifies the package, authorized destination, and intended result. drbt resolves the corresponding publishing capability and verifies the package identity before submission. If the registry acknowledges the upload but the requested clean installation fails, drbt retains the upload receipt and keeps the installation issue open. Recovery starts by reading the destination’s actual state before considering another write.

## Implementation status

This standalone repository contains the architecture and roadmap, not an installable engine. Each product establishes conformance for its own version and tested scope. The governing document’s **YOU ARE HERE** section summarizes reported product results, and its **Living engineering and acceptance ledger** tracks the evidence required for the shared architecture. [Read the architecture and acceptance ledger](MDBO.md#living-engineering-and-acceptance-ledger).

**Start here:** [MDBO specification](MDBO.md) · [Implementation roadmap](ROADMAP.md) · [LIFE Technology](https://life.thewreck.org/)

# MDBO v1 Roster

This is the consolidated definition of v1 for the five Wizards reviewed on December 20, 2026. It is not a release-status report, an assigned version number, or permission to publish. The LIFE Technology Master Roadmap governs priority; each product roadmap governs its own release gate. If a definition changes, reconcile the source roadmap before updating this roster. Source paths shown as code refer to maintainer checkouts; they are not public links.

| Wizard | Master Roadmap | Product release gate | Mature Pocketverse body |
| --- | --- | --- | --- |
| drbt | −5 | Step 7, stable commercial release after external beta | Venus |
| chronos | −4 | Step 7, free public plugin on Microsoft VS Marketplace and Open VSX | Jupiter |
| Start | −3 | Step 3, publication readiness and release through drbt, between 2.2.9 and 2.2.10 | Mercury |
| auth | −2 | End of Step 2, free plugin release through drbt | Earth |
| AUTO | −1 insertion; later Master 18 | Step 9, free public plugin on Microsoft VS Marketplace and Open VSX | Mars |

## drbt · Distribution and SEO

**v1:** A stable plugin that independently takes an approved artifact through a supported publishing route, verifies users can find and access the result, and recovers without publishing twice.

**Release proof:** Complete external beta with independent users. Verify a clean-profile install, a meaningful distribution operation, public listing and discoverability where applicable, recovery, and a durable receipt. Qualify the advertised routes, not every destination in the catalog.

**Does not count:** Step 4 is bare drbt self-publication and bootstrap, not the stable release. The `v0.1.1` prerelease and a single marketplace listing are not v1. The roadmap calls Step 7 paid, while the product roster lists drbt at $0. This document does not settle stable-release pricing.

Source: [drbt ROADMAP.md](https://github.com/TitaniumShinobi/drbt/blob/main/ROADMAP.md), Steps 4 and 6–7.

## chronos · Temporal orchestration

**v1:** A free `TASK.md` automation plugin that lets users create, edit, pause, and cancel scheduled or event-driven tasks from the composer. It runs only authorized actions, keeps durable receipts, and does not repeat a completed action after restart. For Chatty selfPrompt, chronos wakes the task; Chatty decides whether and what to say.

**Release proof:** Complete Step 6 readiness, then verify the Step 7 public distribution by drbt on Microsoft VS Marketplace and Open VSX. Keep installed task-execution and restart/replay evidence separate from listing evidence.

**Does not count:** The private package, a watchdog run, or a private scheduled-action receipt is not public release. The current chronos roadmap puts publication at Step 7; older references to Step 9 do not govern it. Cross-device recovery is not part of this v1 definition.

Sources: `../chronos/ROADMAP.md`, Steps 1–7; `../chronos/CHRONOS.md`.

## Start · Startup, runtime health, and Genesis

**v1:** A free plugin that can diagnose and repair startup on an unfamiliar repository, prove the intended app actually serves a request, recover without duplicating work, and leave the product operating after Start exits. Genesis can create, add, or rebuild from verified inputs.

**Release proof:** Complete applicable checks through 2.2.9 (Quantum), then Step 3. Verify the exact approved artifact, listing on the authorized supported marketplace, clean-profile install, and a meaningful operation through the normal installed entry point. Retain the release receipt. Step 2.2.10 (GRID) follows publication.

**Does not count:** A fixture alone, publisher account verification, or a private package without verified publication.

Sources: `../start/ROADMAP.md`, §2.2 and Step 3; `../start/START.md`.

## auth · Authentication and handshakes

**v1:** A free plugin that sets up or repairs a consuming product's authentication, verifies the authorized operation, records a sanitized receipt, and exits. The consuming product keeps its identity model, accounts, credentials, and runtime; authentication continues to work without a resident auth service.

**Release proof:** At the end of Step 2, verify the applicable package and listing, publish via drbt, install independently, execute a real authentication operation from the installed plugin, and retain the release receipt.

**Does not count:** A source push or a discovery-only run. Step 3 upgrades drbt's publishing connections using already-published auth; it does not block auth's own release. Unfinished future consuming products do not block Step 2 publication.

Sources: `../auth/ROADMAP.md`, Steps 2–3; `../auth/AUTH.md`, Core.

## AUTO · Deterministic judge and completionist

**v1:** A free, model-null and provider-null plugin that keeps the original objective and definition of done intact, advances a real task through recoverable failures, and calls it complete only after verifying the requested outcome. A task manager tracks work; AUTO judges, advances, and finishes it. Authorized delegation does not introduce a hidden inference fallback into AUTO's core.

**Release proof:** Qualify the real host workflow and complete beta and Step 8 readiness, then publish through drbt at Step 9 to Microsoft VS Marketplace and Open VSX. Keep outcome verification and marketplace evidence separate.

**Does not count:** Day 3's “Hello, AUTO” proves direct contact in an existing host, not completion of a real task or public release.

Sources: `../auto/ROADMAP.md`, real-contact and release gates; `../auto/AUTO.md`, Core and Delegation.

## How the gates fit together

- **Master order is not publisher order.** Bare drbt publishes itself first, then drbt publishes Start, then auth. Published auth upgrades drbt's marketplace connections. chronos has its own gate; its public listing is not a bootstrap prerequisite.
- **Predetermine versions in the roadmap or release plan.** Do not infer a `1.0.0` tag from “v1,” a commit, a README change, or a passing check.
- **Pocketverse:** Verified intermediate milestones advance formation. A body reaches its mature form only when its own v1 publication is verified. No orbit, priority, or marker position decides maturity.
- **MDBO is separate.** The five Wizard releases do not certify the shared backend. Its conformance and release decision remain under [MDBO Roadmap G5](ROADMAP.md#mdbo-backend-gates); no MDBO release number is assigned here. See [MDBO.md](MDBO.md) for the shared contract.

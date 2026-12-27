# ADR-0009: Run the AI matching model on SmartFuture's own hardware

- **Status:** Accepted (local hosting preferred); model and runtime Proposed
- **Date:** 2026-12-27

## Context
Reconciliation uses an AI model to suggest matches between bank transactions and invoices
(REC-012). SmartFuture prefers to host it on its **Mac mini with 64 GB of memory** rather
than use a cloud provider (answer to OQ-012). The task is small: short texts, a few
suggestions a day, and every suggestion is approved by a person.

## Decision
- The AI model runs **locally on the Mac mini**. Bank and client data used for matching
  stays on SmartFuture's own hardware.
- The production backend calls it over the private network through the AI connector
  (REC-034), so the model, runtime or provider can be replaced without changing
  reconciliation.
- If the Mac mini is off, busy or being used for recovery, reconciliation continues with
  rules and manual matching (REC-032).

### Proposed, to confirm by trial (OQ-012)
- **Model:** an open-weight model of roughly 27–35 billion parameters, which fits in 64 GB
  with room to spare. First candidates: Qwen3.8 27B and Qwen3.6 35B-A3B. Choose on accuracy
  against a test set of matches, including half-width katakana payer names.
- **Runtime:** runs directly on macOS rather than in the application's containers, so it can
  use the Mac's graphics processor. It must return output in a fixed structure.
- **Cloud fallback:** off by default. If the local model is not accurate enough, use a hosted
  model processed within Japan (for example Claude through Amazon Bedrock's Japan regions).

## Alternatives considered
- **Cloud provider from the start:** likely more accurate and nothing to maintain, but sends
  data to a third party and has a usage cost. Kept as the fallback.
- **Model on the production Mac:** one machine fewer to depend on, but the model would compete
  with the live system for memory.

## Consequences
- No usage fees, and no cross-border transfer for AI matching (NFR-015).
- The Mac mini now does a production task as well as development and test, so the AI service
  must be kept apart from them and keep no business data (NFR-066).
- SmartFuture is responsible for updating the model and re-checking its accuracy.

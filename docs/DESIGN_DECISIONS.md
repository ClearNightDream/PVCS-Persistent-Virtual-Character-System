# PVCS Design Decisions

This document summarizes the reasoning behind major PVCS architecture choices for developers who are new to the project. It describes design intent and current maturity; it is not a specification of internal implementation rules.

## 1. Scope and Decision Status

PVCS is being developed as a persistent virtual character system. The decisions below distinguish product boundaries, architectural direction, and implementation progress. A defined design is not necessarily implemented, and component-level test results do not constitute end-to-end acceptance.

The labels used here mean:

- **Confirmed Design Decision:** a product boundary or principle explicitly stated as decided in the public documentation.
- **Defined Design, Not Fully Implemented:** an architecture or contract has been described, but the corresponding complete capability is not implemented and verified.
- **Proposed Direction:** a design direction is documented as a recommendation or proposal rather than a settled product decision.
- **Open Decision:** the public documentation does not establish a settled answer to the question.

## 2. Product Scope and Local-first Boundary

### Decision: Single-character v1 scope

**Status:** Confirmed v1 Product Scope. Multi-character interaction remains outside the initial scope; this does not establish a permanent platform restriction.

**Problem:** Persistent identity and relationship continuity require a clear initial product boundary.

**Decision and rationale:** Public `README.md`, §2, defines the initial product scope as a single-user experience centered on one persistent character. Treating that boundary as a way to focus initial engineering on continuity is an interpretation of the scope, not a rationale explicitly recorded as a formal decision. The public documentation does not provide a formal comparison against a general-purpose agent platform, nor does it establish a permanent single-character restriction.

**Alternatives:** Multiple characters and user profiles are identified as possible later scope. A general-agent platform is an author-identified alternative for comparison, not a documented historical decision.

**Trade-offs:** A focused v1 does not provide multi-character interaction, shared character memories, or multi-user operation as initial capabilities.

**Evidence:** Public `README.md`, §§1–3; public `ARCHITECTURE_OVERVIEW.md`, §§1–3.

### Decision: Local-first data and state ownership

**Status:** Confirmed Design Decision for local data and state management; strict local-only inference remains an Open Decision.

**Problem:** Users need local ownership and management of persistent character data, without an inaccurate promise that every part of processing remains on-device.

**Decision and rationale:** PVCS is designed to keep character data and state locally managed. Model inference may use either a local model or a remote API, depending on configuration. When a remote model is used, information included in its context may be sent to that provider. Local-first therefore describes the data and state boundary, not a guarantee of offline inference.

**Alternatives:** Local-model inference and remote API inference are both within the documented model boundary. A strict local-only mode is unresolved.

**Trade-offs:** Remote inference can provide model choice while requiring clear disclosure of what context is sent. Local ownership alone does not settle synchronization, cloud backup, or external-tool policy.

**Evidence:** Public `README.md`, §4; public `ARCHITECTURE_OVERVIEW.md`, §6.

## 3. Stable Identity and Controlled Evolution

### Decision: Separate stable character foundations from dynamic state

**Status:** Confirmed Design Decision as a product principle; the state model and evolution workflow are Defined Design, Not Fully Implemented.

**Problem:** A temporary mood or a single model interpretation should not redefine the character's enduring identity or personality.

**Decision and rationale:** PVCS separates identity and slowly changing personality from more transient dynamic state. This gives short-term conditions room to change while preserving recognizable foundations across interactions. The architecture also keeps character state independent of any one model's private state format.

**Alternatives:** The public documentation distinguishes stable character foundations from dynamic state but does not specify quantitative, narrative, or hybrid personality representations. Freely model-editable identity is inconsistent with the stated stable-identity principle; it is not presented here as a formally evaluated alternative.

**Trade-offs:** Separating state by purpose adds modeling and maintenance complexity. The exact personality dimensions, thresholds, rates, and identity-version drift behavior are not all settled; they should not be presented as fixed product rules.

**Evidence:** Public `DEVELOPMENT_STATUS.md`, §§2–3; public `ARCHITECTURE_OVERVIEW.md`, §§3 and 7.

## 4. State and History Model

### Decision: Event Log, Canonical State, and Change Journal

**Status:** Proposed Direction, with responsibilities Defined in the architecture; not fully implemented as a complete state lifecycle.

**Problem:** The system needs to know what interactions occurred, what the current character state is, and how that state changed, without conflating those responsibilities.

**Decision and rationale:** The proposed hybrid model assigns separate roles:

- **Event Log** records that an interaction or other event occurred and where it came from.
- **Canonical State** is the authoritative representation of the current character state.
- **Change Journal** records state changes for traceability and review.

The current state is not intended to require replaying all historical events or journal entries to be reconstructed.

**Alternatives:** Public `ARCHITECTURE_OVERVIEW.md`, §3, describes a hybrid state-and-history design rather than full event-sourced replay or arbitrary time travel. The project takes the traceability aspects of an append-only history without making replay the source of current state.

**Trade-offs:** The current state and its change history must remain consistent. Because current state is not rebuilt by replay, recovery depends on preserving valid current-state data and backups. Arbitrary time travel is outside this design.

**Evidence:** Public `ARCHITECTURE_OVERVIEW.md`, §3; public `DEVELOPMENT_STATUS.md`, §2.

## 5. Objective Records and Subjective Memory

### Decision: Keep interaction records distinct from character recollections

**Status:** Defined Design, Not Fully Implemented. The distinction between recorded interactions and subjective character memories is established in the architecture; the complete persistent-memory organization and retrieval capability remains unimplemented.

**Problem:** A record that a user made a statement does not prove the statement is objectively true. Likewise, the character's interpretation or emotional response should not be confused with the recorded interaction itself.

**Decision and rationale:** PVCS distinguishes an event's occurrence from the truth of its content, and distinguishes both from the character's subjective memory. For example, an event can establish that the user said “I have a cat”; a character memory may retain that claim as something the user said, without treating it as independently verified fact. Connecting memories to their origins supports traceability and correction.

**Alternatives:** Combining raw interaction records and character recollections in one representation is an author-identified alternative, not a documented historical proposal.

**Trade-offs:** Separate records require provenance and source relationships to be maintained.

**Evidence:** Public `README.md`, §3; public `ARCHITECTURE_OVERVIEW.md`, §4.

## 6. Governed State Changes and Role / Worker Separation

### Decision: Model suggestions require system-managed validation, authorization, and commit

**Status:** The principle that models may propose while the system governs application is a Confirmed Design Decision. The complete pipeline is Defined Design, Not Fully Implemented.

**Problem:** Model-generated content alone is not a reliable basis for persistent state changes. State updates must be checked for validity, authorization, evidence, and consistency, and recorded in a way that avoids partial or duplicated changes.

**Decision and rationale:** PVCS treats a model output as a proposal rather than a write. System-managed validation determines whether the proposed change is acceptable; authorization determines whether it may be applied in its context; the commit mechanism is responsible for applying the state change and its corresponding record consistently. These are separate responsibilities, not interchangeable approvals.

**Alternatives:** Directly persisting model output without a system-managed decision is an author-identified alternative, not a documented historical comparison.

**Trade-offs:** A governed update path adds implementation complexity and requires reliable handling of concurrency, retries, and failures. Public `DEVELOPMENT_STATUS.md`, §§2–3, describes the governed commit-validation process, while reporting that the complete atomic state-commit pipeline, receipt persistence and replay, and end-to-end verification remain unfinished.

**Evidence:** Public `DEVELOPMENT_STATUS.md`, §§2–3; public `ARCHITECTURE_OVERVIEW.md`, §5.

### Decision: Separate character interaction from delegated task execution

**Status:** Proposed Direction; not a fully implemented system.

**Problem:** Task execution should not define the character's personality or presentation.

**Decision and rationale:** The target architecture distinguishes the **Role Layer**, responsible for character-facing interaction and coordination, from the **Worker Layer**, responsible for tasks delegated by that layer. This separation is intended to let a character retain its identity while using execution capabilities.

**Alternatives:** A single combined interaction-and-execution agent is an author-identified alternative; the public documentation does not establish it as a formally evaluated or rejected option.

**Trade-offs:** Separation introduces coordination and integration work. The public documentation does not establish a complete delegation protocol or end-to-end Role-to-Worker workflow.

**Evidence:** Public `README.md`, §3; public `ARCHITECTURE_OVERVIEW.md`, §2.

## 7. User Governance, Deletion, and Open Decisions

### Decision: Users should be able to understand and manage character data

**Status:** User access and management are Confirmed Design Decisions at the requirement level. The detailed interface and deletion behavior are Defined Design, Not Fully Implemented, or Open Decisions.

**Problem:** Persistent memories and state shape future interactions. Users need a way to inspect and correct errors and to control data they no longer want retained or used.

**Decision and rationale:** The architecture treats user visibility, correction, and management as core goals. The public documentation does not define concrete deletion scopes, deletion behavior, or their implementation.

**Alternatives:** The public documentation does not specify concrete deletion scopes or deletion implementation, so this document does not present a specific deletion behavior as settled. The default deletion behavior remains unresolved. A deletion UI and the broader character-management experience are not complete.

**Trade-offs:** Meaningful user control requires clear explanations of available management actions. The public documentation does not establish a default deletion behavior or specify the corresponding implementation and user experience.

**Evidence:** Public `README.md`, §4, and public `ARCHITECTURE_OVERVIEW.md`, §5 support the user-governance, review, and management principles described here. These references do not specify deletion semantics or implementation.

### Open decisions that affect public claims

- Whether to offer a strict local-only inference mode remains unresolved. Do not describe PVCS as fully offline.
- The scope of external network tools remains unresolved.
- The default deletion behavior remains unresolved; do not present any one deletion scope as the product default.
- Identity-version drift handling and detailed personality-evolution parameters remain unresolved or subject to calibration.
- The desired degree of background autonomy remains unresolved.

These decisions should remain visible as open questions until resolved. Architectural recommendations and implementation plans must not be presented as completed capabilities.

---

PVCS remains under active development. The public development status reports P0 as completed and P1 controlled state management as in progress. Targeted component tests do not amount to end-to-end acceptance of the complete character system.

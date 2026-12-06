# PVCS Architecture Overview

PVCS (Persistent Virtual Character System) explores how a virtual character can remain recognizable across conversations while developing through a lasting relationship with its user. This document introduces the system's architectural direction and distinguishes that direction from the capabilities currently implemented.

## 1. Purpose and Product Boundary

PVCS is intended to be more than a chat interface with a longer conversation history. It aims to combine a stable character identity with persistent, traceable experience and carefully managed state.

The language model is an expressive and reasoning component, not the character's sole source of identity or continuity. PVCS is designed to manage character data and state around model interactions so that these can remain meaningful across sessions and, over time, across model choices.

PVCS is an engineering project, not yet a complete end-user character application. The architecture describes a direction for a single persistent character experience; it does not claim that long-term memory, a desktop application, or autonomous operation is currently available.

## 2. System Architecture and Layers

The conceptual architecture separates character interaction, delegated work, and the services that preserve state. The separation is intended to keep task execution from defining the character's personality.

```mermaid
flowchart TB
    subgraph target["Conceptual target architecture — not a diagram of fully implemented capabilities"]
        User["User"]
        Role["Role Layer<br/>Character interaction and expression"]
        Worker["Worker Layer<br/>Delegated task execution"]
        Model["Configured language model<br/>Local or remote"]
        State["Character State Services<br/>Identity, personality, relationship, dynamic state"]
        Memory["Memory and Experience<br/>Traceable records and subjective recollections"]
        Governance["Governance &amp; Validation<br/>System-managed validation and authorization"]
        Records["Event Log<br/>Canonical State<br/>Change Journal"]
        User --> Role
        Role <--> Model
        State -->|state context| Role
        Memory -->|memory context| Role
        Role -->|state proposals| Governance
        Model -->|state suggestions| Governance
        Governance -->|authorized state changes| Records
        Role -. delegates work .-> Worker
        Worker -. returns task results .-> Role
        Records -->|current state| State
        Records -->|memory records| Memory
    end
```

This diagram communicates intended responsibilities and relationships. In particular, it does not imply a completed Role-to-Worker workflow or a fully integrated character runtime.

- **Role Layer (target responsibility):** manages character-facing interaction, expression, and coordination. It represents the character in conversation but does not own unrestricted authority over persistent state.
- **Worker Layer (target responsibility):** executes work delegated by the interaction layer, independently of the character's personality and presentation. Its complete execution flow and integration are not established here.
- **Character state and memory services (architectural direction):** organize persistent character information and provide relevant context to interaction.
- **Event Log, Canonical State, and Change Journal (architectural direction):** distinguish recorded occurrences, the current state, and the history of changes.
- **Language model:** provides reasoning and expression. PVCS is designed not to depend on a particular model's private state format for character identity.

## 3. Character State Model

The target state model separates information by purpose and expected rate of change. The categories below explain the design, not a claim that each category is already implemented as a complete feature.

- **Identity** describes who the character is and supplies stable foundations.
- **Personality** describes recognizable traits and behavioral tendencies. It is intended to change slowly, if at all.
- **Relationship** describes the character's accumulated relationship context with the user.
- **Memory** represents what the character recalls from experience, together with information about how that recollection was acquired.
- **Dynamic state** represents temporary conditions, such as a current mood or energy level, and can change more readily than personality.
- **Activities and plans** represent current or intended activity, distinct from remembered events.
- **Runtime state** concerns operation of the system, such as a session, and is not itself part of the character's identity.

These distinctions help prevent a temporary mood from being treated as a lasting personality trait, or system details from being mistaken for character attributes. They also give different kinds of state different expectations for persistence and change.

### Events, current state, and change history

The architecture gives three related records distinct jobs:

- **Event Log:** records that an interaction or other event occurred, along with its origin. A record can establish that a statement was made; it does not, by itself, establish that the statement's content is objectively true.
- **Canonical State:** represents what the system currently treats as the character's state. It is the current reference for interaction rather than a value that must be reconstructed by replaying every historical change.
- **Change Journal:** records how state changes were proposed or applied, supporting traceability and review. It explains the history of changes but is not intended to be the required mechanism for rebuilding current state.

The architecture is a hybrid state-and-history design, not a promise of full event-sourced replay or arbitrary time travel.

## 4. Memory and Provenance

PVCS distinguishes **objective records of interaction** from **subjective character memories**. An event record can say, for example, that the user said “I have a cat.” The character's memory may represent “the user has a cat,” but that interpretation is a recollection of a claim, not independent proof that the claim is true.

Keeping these concepts separate supports both continuity and correction. Events provide traceable origins; memories provide a character-oriented interpretation of experience. A memory should retain a connection to the experience or other evidence from which it came, so that its origin can be understood.

The design uses provenance to describe the kind of support behind a recollection. A user's repeated statement, a user's explicit confirmation, and a value observed by the system are different kinds of evidence, not interchangeable scores or guarantees of truth. The model may help formulate a memory, but the architecture assigns evidence interpretation to the surrounding system rather than relying on the model's self-reported certainty.

Long-term memory organization and retrieval remain development goals. The design concepts in this section should not be read as a claim that a complete persistent memory feature is currently available.

## 5. Controlled Character Evolution

PVCS aims to preserve recognizable character foundations while allowing gradual development through interaction. Stable identity and core personality are treated differently from short-lived state: a momentary emotion is not, on its own, a reason to redefine who the character is.

The target architecture places system-managed checks between a model's suggestion and a persistent state change. Those checks are intended to consider the kind of state being changed, its evidence, and whether the change fits the character's boundaries. The user remains central to reviewing and managing character data.

This is a design principle, not a claim that every state domain already has a complete update, review, or evolution workflow. The detailed policy and its thresholds remain subject to implementation and validation; this overview does not introduce new rules for them.

## 6. Local-first and Runtime Boundary

In PVCS, **local-first describes the intended ownership and management of data and character state**. It does not guarantee that model inference happens on the user's device.

The architecture allows for a configured model to be local or remote. If a remote model is used, information included in the model context may be sent to that provider. Therefore, “local-first” should not be read as “all processing is offline” or “no data ever leaves the device.” Whether to offer a strictly local-only mode and the scope of any external tools remain unresolved product questions.

The project is designed to keep character state independent of a particular model, while model integration and the end-user runtime continue to develop.

## 7. Implementation Status and Limitations

The status below separates verified implementation from architectural intent. Passing a component test is evidence for that component and test scope only; it is not acceptance of the complete PVCS system.

### Implemented and Verified

- **P0 engineering foundation:** the public development status reports a TypeScript strict-mode ESM environment, SQLite integration, initial database initialization, integrity and schema validation, and regression-testing infrastructure as completed.
- The reported P0 verification includes type checking, database initialization checks, corruption handling, 13/13 tests in the listed Vitest suite, 61/61 SQL regression checks, and 30/30 additional SQL verification checks.

These results verify the reported foundation and checks. They do not establish that the full character architecture or an end-user product has passed system-wide acceptance.

### Architecture Defined, Not Fully Implemented

- The separation of stable identity, personality, relationship, memory, dynamic state, activity/plans, and runtime state.
- The distinct roles of Event Log, Canonical State, and Change Journal.
- Provenance-aware memories and the distinction between a recorded statement and a verified fact.
- The target separation between the Role Layer and Worker Layer.
- Controlled character evolution as a principle for preserving identity while permitting gradual change.

### In Development

- **P1 controlled state management:** authorization boundaries, validation and preflight checks, journal-writing foundations, and compare-and-swap concurrency foundations are reported as implemented in part and under active development.
- The complete atomic state-commit pipeline, including receipt persistence and replay, conflict handling, and end-to-end verification, is not complete.
- The December 5, 2026 targeted test run reported 57 tests across five relevant files passing. The development status explicitly limits this result to those component tests; it does not verify the full state-commit workflow.

### Future Direction

- Complete persistent long-term memory and retrieval.
- A full character-state lifecycle and controlled development experience.
- Model integration and cross-model behavioral consistency.
- A complete desktop application and user-facing management interface.
- Any autonomous operation beyond the limited behavior that may be defined and verified later.

These directions are not current capabilities. Public `DEVELOPMENT_STATUS.md`, §2, records P0 as completed and P1 as in progress.

---

For verified milestones and the latest project status, see [Development Status](DEVELOPMENT_STATUS.md).

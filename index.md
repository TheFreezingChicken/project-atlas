<!--
Copyright 2026 The Freezing Chicken

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Project Atlas

## Purpose

The Project Atlas is a structured, continuously maintained body of descriptive knowledge about a software project. It covers what the application offers, how it is designed, how its development is organized, and what work has recently been carried out.

The Atlas serves a distinct purpose alongside source code documentation, generated API references, and public documentation websites. It complements these resources by providing project context independently of the source code.

## Root structure

The Project Atlas is located in the `project-atlas/` directory at the root of the project repository. It contains three main directories and may also contain `CUSTOMIZE.md`:

```text
project-atlas/
├── application-design/
│   ├── overview/
│   ├── ui/
│   └── internals/
├── development-plan/
├── recent-history/
└── CUSTOMIZE.md (optional)
```

| Directory | Purpose |
| --- | --- |
| `application-design/` | Describes the intended application, including its functionality, user interface, and internal technical design. |
| `development-plan/` | Defines the chronological sequence of development phases and subphases. |
| `recent-history/` | Records recently completed units of work and their historical branch contexts, independently of Git commit granularity. |

All three directories use hierarchical structures composed primarily of subdirectories and Markdown documents. Subdirectories organize related information, while documents describe individual subjects. Other file formats may be used where a particular subject requires a more suitable representation, especially within the Application Design.

Directory and file names use descriptive English names in `kebab-case`, subject to the numbering convention defined for the Development Plan and the branch-path and entry filename conventions defined for the Recent History.

## Project-specific customizations and exceptions

The optional `project-atlas/CUSTOMIZE.md` document describes how the project customizes the base Project Atlas structure and conventions. It sits alongside `application-design/`, `development-plan/`, and `recent-history/`.

The file can be used to document additions and project-specific conventions that supplement this specification, such as a recurring document type or a naming convention within a particular directory. It can also record explicit exceptions that modify, override, or waive a rule of this specification for the project.

When present, `CUSTOMIZE.md` is the first reference for applying conventions and navigating the Project Atlas. Where an exception conflicts with this specification, it takes precedence within that scope. If `CUSTOMIZE.md` is absent or empty, this specification applies as written.

## Application Design

The `application-design/` directory describes the application from a design perspective: what it offers, how it appears, how it behaves, how its data and internal mechanisms are organized, and how its constituent parts relate to one another.

The Application Design is organized by subject. Its hierarchy reflects the natural decomposition of the application into features, screens, functional areas, technical domains, and other relevant subjects.

### Hierarchy and naming

The Application Design uses descriptive, unnumbered directory and file names. Subdirectories and Markdown documents may coexist at the same level wherever this is appropriate for the subject being described. The order of sibling entries does not matter.

The default top-level structure consists of three directories:

```text
application-design/
├── overview/
├── ui/
└── internals/
```

Each directory describes a different perspective of the same application, as defined below. Its internal hierarchy loosely mirrors how the application elements it documents are grouped and nested, whether they belong to the user interface, data model, application logic, or another part of the application.

### Descriptive perspectives

The three Application Design directories describe the same application from three complementary perspectives. Their distinction is not based solely on the subject being documented, but on the position of the observer, the level of abstraction, and the nature of the information being described.

| Directory | Perspective | Application considered as | Focus |
| --- | --- | --- | --- |
| `overview/` | External perspective of a prospective user | A product | What the application offers. |
| `ui/` | Experiential perspective of a user directly observing and interacting with the application | An experience | What the user experiences. |
| `internals/` | System perspective | A system | How the system operates. |

These perspectives define how documents should be written, not merely how they should be categorized. A single feature may be described in all three directories, provided that each description remains within its respective perspective.

The perspectives do not require the literal use of first-person narration. Documents should generally use descriptive third-person language, with the subject and framing appropriate to the perspective being represented. The questions below are phrased from the corresponding observer's point of view to clarify the intended scope of each directory.

### Overview

**Path:** `project-atlas/application-design/overview/`

**External perspective — Capability**

> What the application offers.

The Overview describes the application from the perspective of a prospective user or customer observing it from the outside, without assuming that they have already installed, opened, or used it. Its purpose is to explain what the application offers, what users can accomplish with it, which problems it can solve, and what users can expect from using it.

Its documents should answer questions such as:

- What can this application do for me?
- What problems can it solve?
- What capabilities does it offer?
- What can I expect if I install and use it?

Descriptions should use accessible, natural language that would be understandable to a prospective user or customer without knowledge of the underlying software architecture or familiarity with the application's interface. The application and its users are the primary subjects of the description, with an emphasis on capabilities, benefits, and outcomes rather than their concrete realization.

Appropriate subjects include:

- The application's purpose and general functionality.
- The problems it addresses and the capabilities and benefits available to users.
- Individual features and their distinctive characteristics.
- User-facing rules or limitations that are relevant to understanding what a feature offers.

The Overview must remain independent of specific user interface arrangements and internal technical mechanisms. It should not describe individual screen layouts, navigation links between screens, UI components, data structures, database schemas, API mechanisms, or implementation details.

The distinction is between describing what a feature enables a user to do and describing how that feature is presented or technically realized.

### UI

**Path:** `project-atlas/application-design/ui/`

**Experiential perspective — Experience**

> What the user experiences.

The UI directory describes the application from the perspective of a user who has it directly in front of them and is observing and interacting with it. Its purpose is to explain what the application looks like, what the user encounters during its use, and what observable changes occur in response to specific interactions or other events.

Its documents should answer questions such as:

- What does the application look like?
- What will I see in front of me?
- Which elements can I interact with, and how?
- What exactly will I see happen when I perform a particular action or when a relevant event occurs?
- How do I navigate between different parts of the application?

Descriptions should be written as if an observer were directly experiencing the application and describing its interface. Screens, components, user actions, and observable interface behavior are the primary subjects of the description. Unlike the Overview, the UI perspective requires concrete details of how functionality is presented and experienced.

Appropriate subjects include:

- Pages, screens, dialogs, and other interface surfaces.
- Visual appearance, layouts, and user interface components.
- Component states and visible feedback.
- User interactions and their observable consequences.
- Navigation between pages, screens, and other interface surfaces.
- User-facing workflows and conditional interface behavior.
- Observable interface responses to events that are not directly initiated by the user.

Descriptions should be limited to what users can perceive, interact with, or understand through the interface. Internal implementation mechanisms, data processing, and other non-visible technical behavior belong to Internals.

References to internal mechanisms are permitted when necessary to explain observable behavior, but they should remain limited to the relevant interface consequence. Detailed explanations of those mechanisms should be provided in the corresponding Internals documents.

### Internals

**Path:** `project-atlas/application-design/internals/`

**System perspective — Mechanism**

> How the system operates.

The Internals directory describes the application from the perspective of the system itself: what inputs it receives, which events it experiences, how it interprets and processes them, what operations it performs in response, and how its internal and external components communicate. Its purpose is to explain how the application works behind the scenes, independently of the specific visual presentation of its functionality.

Its documents should answer questions such as:

- What inputs and events does the system receive, whether originating from the user, internal components, or external systems?
- How does the system interpret, validate, and process those inputs or events?
- What operations, state changes, or other responses result from them?
- How is information structured, stored, retrieved, and managed?
- How do internal components and external systems communicate and exchange information?

Descriptions should take the system as the primary frame of reference. The system, its components, services, data, and events are the primary subjects of the description. Where applicable, descriptions explain the causal relationships between incoming stimuli, internal processing, and resulting operations or communications. This perspective also includes static structures and relationships that exist independently of any particular event.

Appropriate subjects include:

- Backend architecture, client-side non-visual logic, and internal application mechanisms.
- Data models, structures, relationships, and constraints.
- Business logic, validation, and internal processing rules.
- Inputs, events, internal state, and the mechanisms that respond to or modify them.
- Information flow and data exchange between components or systems.
- Local storage, databases, and persistence mechanisms.
- Online connectivity, networking, APIs, and external services.
- Authentication, authorization, and session management.
- Synchronization and other internal coordination mechanisms.

Internals may contain detailed technical descriptions wherever necessary to explain the application's design. Its focus remains descriptive: defining the responsibilities, relationships, structures, and behavior of technical components rather than serving as a substitute for source code or generated code-level documentation. Descriptions of interface appearance and observable interactions belong to UI; user-oriented descriptions of capabilities and benefits belong to the Overview.

### Separation of perspectives

The Overview, UI, and Internals may describe the same feature from different perspectives without duplicating the full contents of one another. The appropriate destination for a piece of information is determined by the perspective of that information, not by the feature to which it belongs.

For example, the following descriptions illustrate how the same feature can be documented across all three perspectives. The particular behaviors are illustrative and impose no requirements on the Project Atlas.

#### Account authentication

| Perspective | Description |
| --- | --- |
| Overview | The application allows users to create personal accounts, securely access their information, and maintain access to their personal data across multiple devices. |
| UI | The login screen displays email and password fields and a sign-in button. Selecting the button displays a loading indicator. Failed authentication produces an explanatory error message, while successful authentication redirects the user to the home screen. |
| Internals | Upon receiving an authentication request, the system validates the supplied credentials and forwards them to the authentication service. If authentication succeeds, the system securely stores the session credentials and updates its authentication state. Expired sessions are renewed through the token refresh mechanism. |

#### Hierarchical note organization

| Perspective | Description |
| --- | --- |
| Overview | Users can organize their notes into hierarchical folders, allowing them to group related information and maintain a structured personal knowledge base. Notes and folders can be reorganized as their needs evolve. |
| UI | The notes screen presents folders and notes in a hierarchical tree. Selecting a folder expands its contents. Users can drag notes onto other folders to relocate them, and the destination folder is visually highlighted while a note is dragged over it. |
| Internals | Each note is associated with a parent folder through a unique identifier. When a relocation request is received, the system validates the destination, updates the parent association, persists the change, and notifies the relevant state observers. Folder relocation requests are validated to prevent circular parent-child relationships. |

#### Offline synchronization

| Perspective | Description |
| --- | --- |
| Overview | The application remains usable without an internet connection. Changes made offline are automatically synchronized across devices once connectivity is restored. |
| UI | When the device loses internet connectivity, an offline indicator appears in the application header. Editing remains available. Once connectivity is restored, the offline indicator disappears and a synchronization indicator is displayed until synchronization is complete. |
| Internals | When connectivity is lost, the synchronization service suspends outbound requests while local modifications continue to be recorded in a persistent operation queue. Upon receiving a connectivity restoration event, the service processes the pending operations, resolves synchronization conflicts, and updates the local synchronization state. |

These examples demonstrate that the distinction applies equally to user-initiated actions, externally triggered events, and persistent system characteristics.

When a subject crosses multiple perspectives, each document should describe the aspects relevant to its own directory and refer to other documents as necessary for additional context.

### Maintenance and relationship to the Development Plan

The Application Design is a living description of the application and must be kept up to date as the application's design evolves. Changes to functionality, interface behavior, data structures, or internal mechanisms should be reflected in the relevant design documents.

The scope of the Application Design is limited to the intended design and the application's established current design. The intended design takes precedence wherever the two differ and may include functionality or technical mechanisms that are still pending. The Atlas's record of implementation history comes solely from contemporaneous entries in [Recent History](#recent-history). Descriptions of past or superseded implementations of the application are excluded from the Application Design.

During each development phase, the Application Design serves as the blueprint for implementing planned work. Established design decisions that emerge during implementation are added when they have yet to be documented.

The Application Design and Development Plan must remain coherent with one another. The Application Design describes what the application is intended to be. The Development Plan describes the chronological process through which that design is realized.

Where a phase calls for a temporary implementation, the temporary approach is described in the relevant Development Plan phase. The intended design defines the target for that work. The relevant Development Plan phases also provide context for design elements that are still pending.

## Development Plan

The `development-plan/` directory describes the work needed to realize the intended application documented in the Application Design. Its hierarchy represents a chronological decomposition of development work into phases and increasingly specific subphases.

### Hierarchy and naming

Every ordinary directory or Markdown document in the Development Plan represents a development phase or subphase:

- A directory represents a composite phase that groups multiple subordinate phases or subphases.
- A Markdown document represents a terminal phase or subphase, describing the development work at the most specific level of the plan.

All phase entries are prefixed with a two-digit sequential number, followed by a hyphen and a descriptive name. Numbering starts at `01` and increments by one within each directory, regardless of the nesting depth. Each directory therefore has its own independent sequence.

```text
01-<phase-name>/
02-<phase-name>/
```

or:

```text
01-<subphase-name>.md
02-<subphase-name>.md
```

The numeric prefix represents the intended chronological execution order among sibling entries. It is not a globally unique identifier, a priority score, or a numbering scheme shared across different directories.

The planned sequence follows the numbered entries at each level and places a composite phase's subphases before its next sibling phase.

### Directory overviews

Any directory within the Development Plan, including `development-plan/` itself, may contain a special Markdown document named `00-overview.md`.

This document describes the containing directory and the phase or collection of phases it represents as a whole. It may provide general context, objectives, scope, or other information that applies across its subordinate entries.

The `00` prefix is reserved for this purpose. An overview is not an executable development phase and does not participate in the chronological sequence, which always starts at `01`.

Overview documents are optional and may appear at any depth of the hierarchy.

### Status sections

Every Markdown document in the Development Plan starts with a document title followed by `## Status` as its first section. This applies to terminal phase documents and to every `00-overview.md`, including the root overview when present.

The Status section briefly summarizes what has been completed, what is in progress, and what remains within the scope of the document. It records the current state at the level of detail appropriate to the phase or overview. A single sentence such as “Implementation has not started” is sufficient when no implementation work has been completed and none is in progress.

For example, a terminal phase document could begin as follows.

```markdown
# Build the Settings Interface

## Status

The settings screen is in place. Editing preferences is in progress.
Resetting preferences remains pending.
```

### Homogeneous directory contents

Each directory must contain **either phase directories or terminal phase Markdown documents, never a mixture of the two**. The optional `00-overview.md` document is the sole exception to this rule.

Consequently, a directory may contain:

- Numbered subdirectories, optionally accompanied by `00-overview.md`.
- Numbered Markdown documents, optionally accompanied by `00-overview.md`.

This restriction applies independently to each directory. Different branches may have different depths, and one directory may contain terminal phases while another contains composite phases.

The restriction preserves the chronological readability of the numbered plan in file managers and repository explorers that display directories separately from files. Mixing phase directories and phase documents among siblings could cause the displayed order to contradict the intended execution order, regardless of their numeric prefixes.

The position of `00-overview.md` in such interfaces does not affect the chronology because it is contextual documentation rather than a phase.

If a phase needs to coexist with composite phases, it must be represented by a directory with its own terminal phase document rather than by a Markdown document directly alongside the other phase directories.

### Example

The following illustrative Development Plan represents three major phases of a mobile application project: user interface development, backend development, and online connectivity.

```text
development-plan/
├── 00-overview.md
├── 01-user-interface/
│   ├── 00-overview.md
│   ├── 01-application-layout.md
│   └── 02-navigation.md
├── 02-backend/
│   ├── 01-data-models.md
│   └── 02-business-logic.md
└── 03-online-connectivity/
    ├── 00-overview.md
    ├── 01-remote-services/
    │   ├── 01-api-integration.md
    │   └── 02-data-exchange.md
    └── 02-synchronization/
        ├── 01-local-remote-sync.md
        └── 02-conflict-resolution.md
```

The example illustrates the independent numbering of sibling entries, the distinction between composite and terminal phases, the optional presence of overview documents, and the possibility of branches with different nesting depths. The specific phases and subphases are project-dependent and are not part of the standard structure.

### Maintenance and navigation

The Development Plan is a chronological reference for the work needed to realize the intended application. Upcoming phases may be refined as development requirements evolve.

The Development Plan may be pruned as phases are completed. Retention of a completed phase is recommended only while the source code still contains temporary implementations introduced by that phase. Removal is recommended once the affected source code has reached a stable state that substantially matches the relevant Application Design.

The following conventions apply when navigating the Development Plan.

1. The directory's `00-overview.md`, if present, provides the overall context.
2. Numbered phase entries are read in ascending order.
3. The same reading order applies at each level of a composite phase, with overview documents providing context where available.
4. Terminal phase documents describe specific development work.
5. Relevant Application Design documents explain the features, interfaces, data structures, and technical behavior on which phases depend.

The numeric order expresses the planned sequence of work. Each document's [Status section](#status-sections) records current progress.

## Recent History

The `recent-history/` directory preserves development context across tasks and sessions. Its entries are written as work takes place or upon completion of a unit of work. Over time, these entries form the Atlas's historical record of work performed.

The Recent History complements the Application Design and Development Plan. The Application Design describes the intended application, the Development Plan lays out the work to realize it, and the Recent History records the work carried out.

### Branch hierarchy

The history is organized into directories representing Git branches and their historical derivation relationships. A root branch is represented directly under `recent-history/`. A branch derived from another branch is represented within the directory corresponding to its parent branch.

Each Git branch name is represented by a single directory name. Slashes within the branch name are replaced with `~`. Each other character disallowed in directory names on the project's supported filesystems is replaced with `_`. Directory boundaries represent historical branch derivation relationships.

For example, `feature/login|fallback` is represented as `feature~login_fallback` when a supported filesystem disallows `|` in directory names.

For example, if `feature/authentication` is derived from `core`, `login` is derived from `feature/authentication`, and `codex/fix-validation` is derived from `login`, the history may be organized as follows:

```text
recent-history/
└── core/
    ├── 2026_12_06, 09_00_00Z (+01_00 = 10_00_00), set up project.md
    └── feature~authentication/
        ├── 2026_12_06, 10_00_00Z (+01_00 = 11_00_00), add authentication.md
        └── login/
            ├── 2026_12_06, 11_00_00Z (+01_00 = 12_00_00), build login screen.md
            └── codex~fix-validation/
                └── 2026_12_06, 12_00_00Z (+01_00 = 13_00_00), fix login validation.md
```

Unlike the Development Plan, a Recent History directory may contain both Markdown entries and subdirectories representing subsequent branch paths.

Each unit of work is recorded in a brief Markdown entry under the history directory corresponding to the branch and derivation context in which that work took place.

### History entry filenames

Each filename begins with the entry's UTC timestamp, in the format `YYYY_MM_DD, HH_mm_ssZ`. The `Z` marks the time as UTC. By default, the timestamp records when the entry was written.

A space separates the UTC time from the parenthesized local time field `(±HH_MM = HH_mm_ss)`. Inside the parentheses, an equals sign with one space on each side separates the system's UTC offset at that instant from the corresponding local time. The offset begins with a literal `+` or `-`, followed by two digits for hours, an underscore, and two digits for minutes. For example, `+01_00` means one hour ahead of UTC. A zero offset is written as `+00_00`.

One or more short titles follow the local time field, with `.md` at the end of the filename. A comma and one space separate the date from the UTC time and precede each title. Each title is a concise English phrase with spaces between words. Multiple titles can identify distinct changes made in the same unit of work. The entry itself provides the details.

For example:

```text
2026_12_06, 09_30_00Z (+01_00 = 10_30_00), update login screen.md
2026_12_06, 10_15_00Z (-03_30 = 06_45_00), fix login validation.md
2026_12_06, 14_25_38Z (+01_00 = 15_25_38), fix login, add password reset.md
```

Sorting by filename orders entries chronologically by their UTC timestamps across all local offsets. In the unlikely event that multiple entries would have the same filename, each entry receives a distinct uppercase letter, starting with `A` and continuing in alphabetical order. This includes any existing entry with the unsuffixed filename. Either entry in a two-way collision may receive `A`. A space and the assigned letter appear immediately after the closing parenthesis, before the comma.

A two-way collision produces these filenames.

```text
2026_12_06, 14_25_38Z (+01_00 = 15_25_38) A, fix login, add password reset.md
2026_12_06, 14_25_38Z (+01_00 = 15_25_38) B, fix login, add password reset.md
```

### History entry content

Each entry records only work already performed at the time of writing. It should briefly describe what was done, its purpose if known, and any relevant changes or context that would help someone understand or resume the work. Entries may document implementation, design, documentation, or other project activities. No mandatory internal heading structure or metadata schema is imposed. Entries should omit source-code diffs and session transcripts and include relevant cross-references where helpful.

Descriptions of planned work belong in the [Development Plan](#development-plan). When planned work is relevant to a history entry, a reference to the corresponding Development Plan phase provides the details. An entry may briefly identify a pending task when the work recorded in that entry laid the groundwork for it.

History entries are independent of Git commits. A unit of work may correspond to multiple commits, several units may be included in one commit, and work may be documented even if it does not produce a commit. No mandatory commit hash association is required. This separation allows individual work steps to remain available even when Git commits are squashed, provided the history files themselves are preserved.

### Rebases and historical branch contexts

The hierarchy represents historical branch contexts in addition to the current Git branch topology. When a branch is rebased onto a different parent branch, existing entries stay at their original paths, and subsequent entries are added under the path corresponding to the new derivation context.

Two history entries are strongly recommended for a rebase or any other operation that changes branch hierarchy or history. The first is written before the operation under the original branch path and records the preparation already performed, with the operation and its target mentioned briefly where relevant to that preparation. The second is written after the operation under the resulting branch path and describes the completed change, including the original branch context.

In the example below, `authentication` initially derives from `core` and is rebased onto `development`, which itself derives from `core`. The `prepare rebase` entry can say “Recorded `core` as the original parent and identified `development` as the rebase target.” The `rebased` entry can say “Rebased onto `development` from `core`.”

```text
recent-history/
└── core/
    ├── authentication/
    │   ├── 2026_12_06, 09_30_00Z (+01_00 = 10_30_00), add login endpoint.md
    │   ├── 2026_12_06, 10_15_00Z (+01_00 = 11_15_00), store session tokens.md
    │   └── 2026_12_06, 10_45_00Z (+01_00 = 11_45_00), prepare rebase.md
    └── development/
        └── authentication/
            ├── 2026_12_06, 13_45_00Z (+01_00 = 14_45_00), rebased.md
            ├── 2026_12_06, 14_00_00Z (+01_00 = 15_00_00), fix login.md
            └── 2026_12_06, 15_30_00Z (+01_00 = 16_30_00), add password reset.md
```

A rebase alone leaves earlier entries intact and exclusively at their original paths. Deleting a Git branch does not automatically require deleting its corresponding history.

### Maintenance and retention

During ordinary development, the Recent History is maintained by appending new entries. Once written, an entry preserves the record of its original unit of work. Its content may be amended only to document work from that same unit that was originally omitted. Work performed later is recorded in a new entry. Planned work is documented in the Development Plan.

Older or no longer relevant entries may be removed when appropriate, and each project determines its retention needs. AI agents should follow the procedure in [Recording completed requests](#recording-completed-requests) when adding or amending history entries.

Projects that need Recent History to persist across clones, merges, and squashes must configure their version-control rules to track history entries. Removing tracked history entries reduces their presence in the current working tree but does not by itself remove their earlier versions from Git's stored history.

### Navigation

The relevant branch's history directory is the starting point for recovering recent work context. Entries are ordered by the UTC timestamps at the start of their filenames, and the most recent entries are the primary reference when work resumes. Earlier derivation paths after a rebase and related branch directories may provide additional context. The Development Plan, Application Design, and source code provide context for planned work, intended behavior, and actual implementation, respectively.

## Cross-references

The directories of the Project Atlas have distinct responsibilities, but they are not isolated knowledge domains. Documents may reference other documents anywhere within the Project Atlas when doing so helps clarify a relationship, provide additional context, or avoid unnecessary duplication.

Cross-references may connect:

- Documents within the same thematic area or development phase.
- Different Application Design perspectives, such as a UI document referring to an authentication mechanism in the Internals.
- Development Plan phases to the Application Design documents that define the functionality being developed.
- Application Design documents to the Development Plan phases relevant to their realization.
- Recent History entries to relevant Development Plan phases, Application Design documents, or other history entries.

Cross-references to other Project Atlas documents use descriptive Markdown links with relative paths. Links should identify the referenced subject clearly and remain valid when the Project Atlas is accessed from another environment.

Cross-references supplement the hierarchical structure without changing the responsibility of the linked documents or the execution order of the Development Plan.

## Navigation guide

The appropriate entry point depends on the information being sought:

| Information needed | Entry point |
| --- | --- |
| What the application offers, which problems it solves, and what prospective users can expect | `application-design/overview/` |
| What users see, how they interact with the interface, and what observable responses occur | `application-design/ui/` |
| How the system receives and responds to inputs or events, manages data, and communicates | `application-design/internals/` |
| In what order functionality is intended to be developed | `development-plan/` |
| How a particular development phase is defined | Its numbered entry within `development-plan/` |
| General context for a composite development phase | Its `00-overview.md`, if present |
| How a design element relates to its planned realization | The relevant Application Design documents and Development Plan phases together |
| What work has recently been carried out and how to recover its context | `recent-history/`, following the relevant historical branch paths and timestamps |

The Application Design's Overview is the starting point for an unfamiliar project. The Development Plan and the relevant design perspectives provide further context according to the task.

The Project Atlas provides the descriptive and design context needed to interpret the project. Source code and other available implementation evidence establish which design elements are operational and how they behave.

## Instructions for AI agents

### Editing the specification

Read this entire file before editing the Project Atlas specification. Use the existing section hierarchy and Markdown conventions to place and format changes.

Write the body of the specification in impersonal, AI-agnostic language. Use declarative statements that describe the relevant component, behavior, or rule. For example, write “Phase entries use two-digit sequential prefixes.”

When a rule or procedure applies specifically to AI agents, refer to them in the third person and link to the relevant instructions. For example, write “AI agents should follow the procedure in [Recording completed requests](#recording-completed-requests) when adding or amending history entries.”

Write instructions for AI agents as direct imperatives. For example, write “Prefix phase entries with two-digit sequential numbers.” Keep the two styles separate by placing all instructions addressed to AI agents within [Instructions for AI agents](#instructions-for-ai-agents).

Prefer editing the Project Atlas specification in the Project Atlas repository or a clone of it (even as a submodule), and use [`CUSTOMIZE.md`](#project-specific-customizations-and-exceptions) for project-specific conventions and exceptions when Project Atlas serves as another project's documentation framework.

### Using the Project Atlas

If present, consult `CUSTOMIZE.md` before applying the conventions or navigating the Project Atlas.

When investigating a specific subject, navigate the corresponding directory hierarchy by its descriptive names and follow relevant cross-references. There is no requirement to read the entire Project Atlas sequentially unless the task calls for a comprehensive understanding of the project.

### Implementation scope

Begin or continue implementation only within the scope explicitly authorized by the user. This applies to work documented in either the Application Design or the Development Plan. The user may authorize one or more phases, subphases, or specific parts of them. Once the authorized work is complete, wait for the user to authorize any further work, including the next phase or the remainder of a partially authorized phase.

Use the user's request to determine the authorized scope and the [Application Design](#application-design) to establish intended behavior. Use the relevant [Development Plan](#development-plan) entries to determine where the work fits in the planned sequence, and follow that sequence within the authorized scope.

### Discrepancies with the plan or design

If the requested work falls outside the scope of the current Development Plan phase or conflicts with the design documented in the Project Atlas, explain the discrepancy to the user and wait for their decision before implementing it. This applies to any part of the application, including the user interface and backend. The user may choose to revise the relevant documentation or explicitly authorize the requested implementation despite the discrepancy.

### Development context and implementation status

Use the [Recent History](#recent-history) to recover recent development context across tasks and sessions. When implementation status matters, verify it using the available development and implementation evidence.

Update the [Status section](#status-sections) of each affected Development Plan document when work starts, is completed, or otherwise changes state. Update any enclosing overview whose progress summary changes as a result.

### Recording completed requests

After completing each user request for the project, automatically create one Markdown entry for that request in the [Recent History](#recent-history). Follow the [branch hierarchy](#branch-hierarchy) and [filename conventions](#history-entry-filenames). Use the instant the requested work was completed for the UTC timestamp and include the system's local time and offset for that same instant.

Follow the [history entry content rules](#history-entry-content). Briefly summarize only the work already performed, including what changed, how, and its purpose if known. Refer to the relevant Development Plan phase for details of planned work. Mention a pending task in passing only if the completed work prepared for it. Omit lists of modified files, line numbers, code snippets, and diffs. Git can provide those details where changes are tracked.

Follow the [maintenance and retention rules](#maintenance-and-retention). Preserve the content of existing entries. Amend an entry only to add omitted work from the unit of work it originally recorded. Record work performed later in a new entry and keep descriptions of planned work in the Development Plan.

For a login screen redesign, an entry could say, “Moved the email and password fields into a single column and added a visible label above each field.”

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

The Project Atlas is a structured, continuously maintained body of descriptive knowledge about a software project. It provides human developers and AI agents with a shared reference for understanding what the application is, what it offers, how it is designed, how its development is organized, and what work has recently been carried out, without requiring them to inspect the source code directly.

The Project Atlas is distinct from source code documentation, generated API references, public documentation websites, and operational instructions for AI agents. Its focus is the project itself: its intended functionality, design, internal organization, development plan, and recent work history.

## Root structure

The Project Atlas is located in the `project-atlas/` directory at the root of the project repository. It contains three main directories and may also contain `CUSTOMIZE.md`:

```text
project-atlas/
├── development-plan/
├── application-design/
│   ├── overview/
│   ├── ui/
│   └── internals/
├── recent-history/
└── CUSTOMIZE.md (optional)
```

| Directory | Purpose |
| --- | --- |
| `development-plan/` | Defines the chronological sequence of development phases and subphases. |
| `application-design/` | Describes the intended application, including its functionality, user interface, and internal technical design. |
| `recent-history/` | Records recently completed units of work and their historical branch contexts, independently of Git commit granularity. |

All three directories use hierarchical structures composed primarily of subdirectories and Markdown documents. Subdirectories organize related information, while documents describe individual subjects. Other file formats may be used where a particular subject requires a more suitable representation, especially within the Application Design.

Directory and file names use descriptive English names in `kebab-case`, subject to the numbering convention defined for the Development Plan and the branch-path and timestamp conventions defined for the Recent History.

## Project-specific customizations and exceptions

The optional `project-atlas/CUSTOMIZE.md` document describes how the project customizes the base Project Atlas structure and conventions. It sits alongside `development-plan/`, `application-design/`, and `recent-history/`.

Use this file to document additions and project-specific conventions that supplement this specification, such as a recurring document type or a naming convention within a particular directory. It can also record explicit exceptions that modify, override, or waive a rule of this specification for the project.

If present, consult `CUSTOMIZE.md` before applying the conventions or navigating the Project Atlas. Where an exception conflicts with this specification, it takes precedence within that scope. If `CUSTOMIZE.md` is absent or empty, this specification applies as written.

## Development Plan

The `development-plan/` directory describes the process through which the application is developed. Its hierarchy represents a chronological decomposition of development work into phases and increasingly specific subphases.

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

The order of the overall plan is obtained by following the numbered entries at each level, recursively completing a composite phase's subphases before proceeding to its next sibling phase.

### Directory overviews

Any directory within the Development Plan, including `development-plan/` itself, may contain a special Markdown document named `00-overview.md`.

This document describes the containing directory and the phase or collection of phases it represents as a whole. It may provide general context, objectives, scope, or other information that applies across its subordinate entries.

The `00` prefix is reserved for this purpose. An overview is not an executable development phase and does not participate in the chronological sequence, which always starts at `01`.

Overview documents are optional and may appear at any depth of the hierarchy.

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

The Development Plan is a chronological reference, not a continuously rewritten description of the application. Upcoming phases may be refined as development requirements evolve, but already completed phases should generally retain their original structure and descriptions, preserving the historical sequence of development.

When consulting the Development Plan:

1. Read the directory's `00-overview.md`, if present, to understand its overall context.
2. Follow the numbered phase entries in ascending numerical order.
3. Recursively descend into composite phases, consulting their overview documents where available.
4. Read terminal phase documents for specific development work.
5. Consult relevant Application Design documents whenever a phase depends on a particular feature, interface, data structure, or technical behavior.

The numeric order expresses the planned sequence of work; it does not, by itself, indicate whether a phase has been completed.

## Application Design

The `application-design/` directory describes the application from a design perspective: what it offers, how it appears, how it behaves, how its data and internal mechanisms are organized, and how its constituent parts relate to one another.

Unlike the Development Plan, the Application Design is organized thematically rather than chronologically. Its hierarchy reflects the natural decomposition of the application into features, screens, functional areas, technical domains, and other relevant subjects.

### Hierarchy and naming

The Application Design uses descriptive, unnumbered directory and file names. Subdirectories and Markdown documents may coexist at the same level wherever this is appropriate for the subject being described.

There is no required sequence of execution or reading among sibling entries, and the Development Plan's numeric prefixes and `00-overview.md` convention do not apply.

The default top-level structure consists of three directories:

```text
application-design/
├── overview/
├── ui/
└── internals/
```

Each directory describes a different perspective of the same application, as defined below. Its internal hierarchy is determined by the application being documented rather than by a universal predefined set of subdirectories or documents.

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

Descriptions should take the system as the primary frame of reference. The system, its components, services, data, and events are the primary subjects of the description. Where applicable, describe the causal relationships between incoming stimuli, internal processing, and resulting operations or communications. This perspective also includes static structures and relationships that exist independently of any particular event.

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

The Application Design describes the intended application, which may include functionality or technical mechanisms that have not yet been implemented. It must not be restricted to the application's currently implemented state.

A difference between the Application Design and the current implementation is therefore not necessarily an inconsistency: it may simply indicate that the corresponding development phase has not yet been reached.

The Application Design and Development Plan must remain coherent with one another. The former describes what the application is intended to be; the latter describes the chronological process through which that design is realized.

When consulting the Application Design, use the relevant Development Plan phases to contextualize design elements that are not yet implemented. Where implementation status matters, verify it using the available development and implementation information rather than assuming that a documented design is already operational.

## Recent History

The `recent-history/` directory provides a concise retrospective record of work actually carried out on the project. Its primary purpose is to help AI agents recover recent development context across tasks and sessions, while also providing human developers with a convenient way to revisit individual steps of work.

The Recent History complements, rather than replaces, the Development Plan and Application Design. The Development Plan describes what is planned to be done, the Application Design describes what the application is intended to be, and the Recent History describes what has actually been done.

### Branch hierarchy

Organize the history into directories representing Git branches and their historical derivation relationships. A root branch is represented directly under `recent-history/`. A branch derived from another branch is represented within the directory corresponding to its parent branch.

The full branch name is appended to the parent branch's history path. Slashes within a branch name are interpreted directly as directory separators, without escaping or special encoding. No structural distinction is required between a directory boundary originating from a slash in a branch name and one originating from a branch derivation relationship. The directory tree is intended for practical navigation, not for unambiguous reconstruction of the Git commit graph.

For example, if `feature/authentication` is derived from `core`, `login` is derived from `feature/authentication`, and `codex/fix-validation` is derived from `login`, the history may be organized as follows:

```text
recent-history/
└── core/
    ├── 2026-12-06T09-00-00Z.md
    └── feature/
        └── authentication/
            ├── 2026-12-06T10-00-00Z.md
            └── login/
                ├── 2026-12-06T11-00-00Z.md
                └── codex/
                    └── fix-validation/
                        └── 2026-12-06T12-00-00Z.md
```

Unlike the Development Plan, a Recent History directory may contain both Markdown entries and subdirectories representing subsequent branch paths.

### History entries and timestamps

Whenever a unit of work is carried out, create a brief Markdown entry in the history directory corresponding to the branch and derivation context in which that work took place.

Name each entry using the UTC date and time at which it is written, in the filename-safe ISO 8601-derived format `YYYY-MM-DDTHH-mm-ssZ.md`. Hyphens replace the time-component colons for filesystem compatibility, and the trailing `Z` denotes UTC.

For example:

```text
2026-12-06T09-30-00Z.md
2026-12-06T10-15-00Z.md
2026-12-06T14-25-38Z.md
```

These names support chronological sorting within a directory and reduce the likelihood of naming conflicts when independent branches are merged. Timestamp collisions are still possible; do not overwrite an existing history entry to resolve one.

Each entry should briefly describe the work actually performed, including relevant changes or context that would help someone resume or understand the work. Entries may document implementation, design, documentation, or other project activities. No mandatory internal heading structure or metadata schema is imposed. Avoid reproducing source-code diffs or session transcripts, and use relevant cross-references where helpful.

History entries are independent of Git commits. A unit of work may correspond to multiple commits, several units may be included in one commit, and work may be documented even if it does not produce a commit. No mandatory commit hash association is required. This separation allows individual work steps to remain available even when Git commits are squashed, provided the history files themselves are preserved.

### Rebases and historical branch contexts

The hierarchy represents historical branch contexts rather than only the current Git branch topology. When a branch is rebased onto a different parent branch, retain the entries at their original paths and create subsequent entries under the path corresponding to the new derivation context.

For example, if `authentication` initially derives from `core` and is subsequently rebased onto `development`, which itself derives from `core`, both contexts can coexist:

```text
recent-history/
└── core/
    ├── authentication/
    │   ├── 2026-12-06T09-30-00Z.md
    │   └── 2026-12-06T10-15-00Z.md
    └── development/
        └── authentication/
            ├── 2026-12-06T14-00-00Z.md
            └── 2026-12-06T15-30-00Z.md
```

Do not move, duplicate, or rewrite earlier entries solely to reflect a rebase. Deleting a Git branch does not automatically require deleting its corresponding history. Subsequent entries follow the current derivation context, while earlier entries retain their original historical context.

### Maintenance and retention

During ordinary development, maintain the Recent History by appending new entries rather than rewriting earlier ones. It is not intended to serve as a permanent, exhaustive archive of all project activities. Older or no longer relevant entries may be removed when appropriate, and no universal retention period is imposed.

Projects that need Recent History to persist across clones, merges, and squashes must configure their version-control rules to track history entries. Removing tracked history entries reduces their presence in the current working tree but does not by itself remove their earlier versions from Git's stored history.

### Navigation

To recover recent work context, begin with the relevant branch's history directory and consult entries in timestamp order, prioritizing the most recent entries when resuming work. Consult earlier derivation paths after a rebase and related branch directories when relevant. Use the Development Plan, Application Design, and source code to establish planned work, intended behavior, or actual implementation where additional context is needed.

## Cross-references

The directories of the Project Atlas have distinct responsibilities, but they are not isolated knowledge domains. Documents may reference other documents anywhere within the Project Atlas when doing so helps clarify a relationship, provide additional context, or avoid unnecessary duplication.

Cross-references may connect:

- Documents within the same thematic area or development phase.
- Different Application Design perspectives, such as a UI document referring to an authentication mechanism in the Internals.
- Development Plan phases to the Application Design documents that define the functionality being developed.
- Application Design documents to the Development Plan phases relevant to their realization.
- Recent History entries to relevant Development Plan phases, Application Design documents, or other history entries.

Use descriptive Markdown links with relative paths when linking to other Project Atlas documents. Links should identify the referenced subject clearly and remain valid when the Project Atlas is accessed from another environment.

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

For a general introduction to an unfamiliar project, begin with the Application Design's Overview, then consult the Development Plan or the relevant design perspectives according to the task at hand.

When investigating a specific subject, navigate the corresponding directory hierarchy by its descriptive names and follow relevant cross-references. There is no requirement to read the entire Project Atlas sequentially unless the task calls for a comprehensive understanding of the project.

The Project Atlas provides the descriptive and design context needed to interpret the project. Its contents should not be treated as proof that a particular design element has already been implemented; the source code and other available implementation evidence may be consulted when the actual implemented behavior must be established.
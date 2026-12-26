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

The Project Atlas is a structured, continuously maintained body of knowledge
about a software project. It covers what the application offers, how it is
designed, how development is planned, which conventions govern the project's
contents, what work has been carried out, and what ideas and possibilities are
being kept for future reference.

The Atlas serves a distinct purpose alongside source code documentation,
generated API references, and public documentation websites. It complements
these resources by providing project context independently of the source code.

## Terminology

The following conventions apply throughout this specification and in discussions
about the Project Atlas.

| Term | Usual meaning |
| --- | --- |
| Project Atlas specification | The rules and conventions defined in this Markdown document (`index.md`). |
| Project Atlas or Atlas | The documentation maintained for the project at hand in `project-atlas/`. Depending on the context, the name may also refer to the specification itself. |
| Main branch | The primary branch of a Git repository, whatever its name. The branch name `main` in examples is illustrative. |

## Root structure

The Project Atlas is located in the `project-atlas/` directory at the root of
the project repository. It contains three required directories and may also
contain `project-conventions/`, `_scratchpad/`, and `CUSTOMIZE.md`.

![Project Atlas root with optional Scratchpad, Application Design, Development Plan, optional Project Conventions, Work Log, and optional CUSTOMIZE.md](assets/svg/project-atlas.svg)

| Directory | Purpose |
| --- | --- |
| `application-design/` | Describes the currently intended application.<ul><li>`overview/`<br>What the application offers.</li><li>`ui/`<br>What users see and how they interact with the application.</li><li>`internals/`<br>How the system operates.</li></ul> |
| `development-plan/` | Defines the order, scope, and constraints of numbered development phases and subphases. |
| `project-conventions/` | Defines the conventions governing source code, resources, and other project files. |
| `work-log/` | Records project and repository changes in their historical branch contexts, excluding edits to Scratchpad content. |
| `_scratchpad/` | Holds notes, drafts, open questions, and alternatives with timestamps for individual ideas. |

The directories use hierarchical structures composed primarily of subdirectories
and Markdown documents. Subdirectories organize related information, while
documents generally describe individual subjects. Other file formats may be used
where a particular subject requires a more suitable representation, especially
in `application-design/`.

Directory and file names use descriptive English names in `kebab-case`. Numeric
prefixes are optional for [fixed sequences in the Application
Design](#fixed-sequences) and required for Development Plan phases. The Work Log
defines its own branch paths and entry filenames. The leading underscores in
[`_scratchpad/`](#scratchpad) and [`_scratchpad/_scrapped/`](#scrapped-ideas)
are explicit exceptions to `kebab-case`.

## Application Design

The `application-design/` directory describes the application from a design
perspective: what it offers, how it appears, how it behaves, how its data and
internal mechanisms are organized, and how its constituent parts relate to one
another.

The Application Design is organized by subject. Its hierarchy reflects the
natural decomposition of the application into features, screens, functional
areas, navigation trees, technical domains, and other relevant subjects.

### Hierarchy and naming

The `application-design/` directory uses descriptive directory and file names,
unnumbered by default. Subdirectories and Markdown documents may coexist at the
same level wherever this is appropriate for the subject being described. Except
for fixed sequences, the order of sibling entries carries no meaning.

The default top-level structure consists of three directories:

![Application Design contains internals, overview, and ui](assets/svg/application-design.svg)

Each directory describes a different perspective of the same application, as
defined below. Its internal hierarchy groups related elements according to the
logical abstractions appropriate to that perspective. Sibling directories may
represent different kinds of abstractions, and the depth of each branch depends
on the subject.

#### Fixed sequences

Across all three perspectives, sibling files or directories may carry sequential
prefixes when the application fixes the relative order of the steps. If a step
can be replaced or reordered, the sequence remains unnumbered.

An optional step may retain its position in a numbered sequence even when the
application skips it. Its own documentation identifies it as optional and
explains when it is skipped. The preceding step, the following step, or both may
also describe the transition.

When used, prefixes start at `01` and increase by one within the sequence. A
hyphen separates the two-digit number from the descriptive name. The numbers
describe the application's behavior and carry no implication about reading
order, priority, or implementation order.

### Descriptive perspectives

The three directories under `application-design/` describe the same application
from three complementary perspectives. Their distinction is not based solely on
the subject being documented, but on the position of the observer, the level of
abstraction, and the nature of the information being described.

| Directory | Perspective | Application considered as | Focus |
| --- | --- | --- | --- |
| `overview/` | External perspective of a prospective user | A product | What the application offers. |
| `ui/` | Experiential perspective of a user directly observing and interacting with the application | An experience | What the user experiences. |
| `internals/` | System perspective | A system | How the system operates. |

These perspectives define how documents should be written, not merely how they
should be categorized. A single feature may be described in all three
directories, provided that each description remains within its respective
perspective.

The perspectives do not require the literal use of first-person narration.
Documents should generally use descriptive third-person language, with the
subject and framing appropriate to the perspective being represented. The
questions below are phrased from the corresponding observer's point of view to
clarify the intended scope of each directory.

### Overview

**Path:** `project-atlas/application-design/overview/`

**External perspective — Capability**

> What the application offers.

The `overview/` directory describes the application from the perspective of a
prospective user or customer observing it from the outside, without assuming
that they have already installed, opened, or used it. Its purpose is to explain
what the application offers, what users can accomplish with it, which problems
it can solve, and what users can expect from using it.

Its documents should answer questions such as:[^examples]

- What can this application do for me?
- What problems can it solve?
- What capabilities does it offer?
- What can I expect if I install and use it?

Descriptions should use accessible, natural language that would be
understandable to a prospective user or customer without knowledge of the
underlying software architecture or familiarity with the application's
interface. The application and its users are the primary subjects of the
description, with an emphasis on capabilities, benefits, and outcomes rather
than their concrete realization.

Appropriate subjects include:[^examples]

- The application's purpose and general functionality.
- The problems it addresses and the capabilities and benefits available to
  users.
- Individual features and their distinctive characteristics.
- User-facing rules or limitations that are relevant to understanding what a
  feature offers.

Descriptions in `overview/` must remain independent of specific user interface
arrangements and internal technical mechanisms. They should not describe
individual screen layouts, navigation links between screens, UI components, data
structures, database schemas, API mechanisms, or implementation details.

The distinction is between describing what a feature enables a user to do and
describing how that feature is presented or technically realized.

### UI

**Path:** `project-atlas/application-design/ui/`

**Experiential perspective — Experience**

> What the user experiences.

The `ui/` directory describes the application from the perspective of a user who
has it directly in front of them and is observing and interacting with it. Its
purpose is to explain what the application looks like, what the user encounters
during its use, and what observable changes occur in response to specific
interactions or other events.

Its documents should answer questions such as:[^examples]

- What does the application look like?
- What will I see in front of me?
- Which elements can I interact with, and how?
- What exactly will I see happen when I perform a particular action or when a
  relevant event occurs?
- How do I navigate between different parts of the application?

Descriptions should be written as if an observer were directly experiencing the
application and describing its interface. Screens, components, user actions, and
observable interface behavior are the primary subjects of the description.
Documents in `ui/` describe how functionality is presented and experienced in
concrete detail.

Appropriate subjects include:[^examples]

- Pages, screens, dialogs, and other interface surfaces.
- Visual appearance, layouts, and user interface components.
- Component states and visible feedback.
- User interactions and their observable consequences.
- Navigation between pages, screens, and other interface surfaces.
- User-facing workflows and conditional interface behavior.
- Observable interface responses to events that are not directly initiated by
  the user.

Descriptions should be limited to what users can perceive, interact with, or
understand through the interface. Internal implementation mechanisms, data
processing, and other non-visible technical behavior belong in `internals/`.

References to internal mechanisms are permitted when necessary to explain
observable behavior, but they should remain limited to the relevant interface
consequence. Detailed explanations of those mechanisms should be provided in the
corresponding documents in `internals/`.

#### Organizing interface descriptions

Directories under `ui/` commonly represent logical groupings that users
recognize as coherent parts of the interface. A directory may represent a
screen, a navigation destination or an entire navigation area, a section of a
screen, a group of shared components, or an interaction that spans several
screens. Any such abstraction can group related descriptions. A single Markdown
document may describe a simple screen or a single component.

The hierarchy often follows the paths users take through the interface. For
example, if users reach account and appearance settings through the same
settings screen, both descriptions naturally belong under `settings/`. Elements
shared across destinations can be grouped outside the navigation tree under a
meaningful abstraction, such as `shared/` for reusable controls or `dialogs/`
for common dialogs. The hierarchy is independent of the component tree and
source code layout.

The following example shows a selection of UI documents and their associated
illustrations.

![UI hierarchy with SVG illustrations for every Markdown document, including two layouts for setup and two states of the color picker](assets/svg/ui.svg)

In this example, `02-setup.md` explains that users with saved preferences skip
setup. They go directly from welcome to confirmation. Whenever setup appears, it
falls between those two screens, so all three filenames can reflect the [fixed
sequence](#fixed-sequences). Confirmation keeps the prefix `03` on both paths.

[Cross-references](#cross-references) connect descriptions across branches and
levels of abstraction. For example, both `editor/toolbar/formatting.md` and
`settings/appearance.md` may link to `shared/color-picker.md`. Each describes
where the picker appears and what the selection affects, while the shared
document describes the picker itself.

#### Illustrating the interface

Every visual aspect of the interface should have one or more SVG illustrations
alongside its textual description. This applies at every scale, from individual
controls and groups of elements to dialogs, entire screens, and complete
layouts. The corresponding Markdown document should embed each illustration near
the relevant text using a relative path and descriptive alternative text.

SVG filenames follow the name of the corresponding Markdown document, including
any numeric prefix.

- **Single visual variant**<br>
  The SVG uses the same base name as the Markdown document. For example,
  `home.md` embeds `home.svg` to show the entire home screen.
- **Multiple visual variants**<br>
  Each SVG uses the Markdown base name followed by a hyphen and a descriptive
  `kebab-case` label identifying the state or layout. For example,
  `color-picker.md` embeds `color-picker-closed.svg` and
  `color-picker-open.svg`. The setup screen uses `02-setup-compact.svg` and
  `02-setup-wide.svg` for `02-setup.md`.

When only one control, marker, or other detail changes, a single illustration of
the full layout usually suffices. The Markdown document for the containing
screen or component should embed a separate SVG showing just the affected
element in its alternative form. A second full illustration is useful when the
change also affects the surrounding layout.

For example, `edit-todo.md` could embed `edit-todo.svg` to show the default
editing screen. If certain to-do items display a star beside the title, the same
document could embed `edit-todo-starred-title.svg` where it explains the star's
meaning. This illustration shows only the title and the star.

For a component with two distinct states, `shared/color-picker.md` in the
hierarchy above could describe the transition as follows.

```markdown
The closed picker shows the current color. Selecting the swatch opens the palette.

![Closed color picker showing a blue swatch](color-picker-closed.svg)

The palette highlights the current color with a check mark. Selecting another
color updates the swatch and closes the palette.

![Open palette with a check mark on blue](color-picker-open.svg)
```

### Internals

**Path:** `project-atlas/application-design/internals/`

**System perspective — Mechanism**

> How the system operates.

The `internals/` directory describes the application from the perspective of the
system itself: what inputs it receives, which events it experiences, how it
interprets and processes them, what operations it performs in response, and how
its internal and external components communicate. Its purpose is to explain how
the application works behind the scenes, independently of the specific visual
presentation of its functionality.

Its documents should answer questions such as:[^examples]

- What inputs and events does the system receive, whether originating from the
  user, internal components, or external systems?
- How does the system interpret, validate, and process those inputs or events?
- What operations, state changes, or other responses result from them?
- How is information structured, stored, retrieved, and managed?
- How do internal components and external systems communicate and exchange
  information?

Descriptions should take the system as the primary frame of reference. The
system, its components, services, data, and events are the primary subjects of
the description. Where applicable, descriptions explain the causal relationships
between incoming stimuli, internal processing, and resulting operations or
communications. This perspective also includes static structures and
relationships that exist independently of any particular event.

Appropriate subjects include:[^examples]

- Backend architecture, client-side non-visual logic, and internal application
  mechanisms.
- Data models, structures, relationships, and constraints.
- Business logic, validation, and internal processing rules.
- Inputs, events, internal state, and the mechanisms that respond to or modify
  them.
- Information flow and data exchange between components or systems.
- Local storage, databases, and persistence mechanisms.
- Online connectivity, networking, APIs, and external services.
- Authentication, authorization, and session management.
- Synchronization and other internal coordination mechanisms.

The `internals/` directory may contain detailed technical descriptions wherever
necessary to explain the application's design. Its focus remains descriptive:
defining the responsibilities, relationships, structures, and behavior of
technical components rather than serving as a substitute for source code or
generated code-level documentation. Descriptions of interface appearance and
observable interactions belong in `ui/`. User-oriented descriptions of
capabilities and benefits belong in `overview/`.

### Separation of perspectives

Documents in `overview/`, `ui/`, and `internals/` may describe the same feature
from different perspectives without duplicating the full contents of one
another. The appropriate destination for a piece of information is determined by
the perspective of that information, not by the feature to which it belongs.

For example, the following descriptions illustrate how the same feature can be
documented across all three perspectives. The particular behaviors are
illustrative and impose no requirements on the Project Atlas.

#### Account authentication

| Perspective | Description |
| --- | --- |
| `overview/` | The application allows users to create personal accounts, securely access their information, and maintain access to their personal data across multiple devices. |
| `ui/` | The login screen displays email and password fields and a sign-in button. Selecting the button displays a loading indicator. Failed authentication produces an explanatory error message, while successful authentication redirects the user to the home screen. |
| `internals/` | Upon receiving an authentication request, the system validates the supplied credentials and forwards them to the authentication service. If authentication succeeds, the system securely stores the session credentials and updates its authentication state. Expired sessions are renewed through the token refresh mechanism. |

#### Hierarchical note organization

| Perspective | Description |
| --- | --- |
| `overview/` | Users can organize their notes into hierarchical folders, allowing them to group related information and maintain a structured personal knowledge base. Notes and folders can be reorganized as their needs evolve. |
| `ui/` | The notes screen presents folders and notes in a hierarchical tree. Selecting a folder expands its contents. Users can drag notes onto other folders to relocate them, and the destination folder is visually highlighted while a note is dragged over it. |
| `internals/` | Each note is associated with a parent folder through a unique identifier. When a relocation request is received, the system validates the destination, updates the parent association, persists the change, and notifies the relevant state observers. Folder relocation requests are validated to prevent circular parent-child relationships. |

#### Offline synchronization

| Perspective | Description |
| --- | --- |
| `overview/` | The application remains usable without an internet connection. Changes made offline are automatically synchronized across devices once connectivity is restored. |
| `ui/` | When the device loses internet connectivity, an offline indicator appears in the application header. Editing remains available. Once connectivity is restored, the offline indicator disappears and a synchronization indicator is displayed until synchronization is complete. |
| `internals/` | When connectivity is lost, the synchronization service suspends outbound requests while local modifications continue to be recorded in a persistent operation queue. Upon receiving a connectivity restoration event, the service processes the pending operations, resolves synchronization conflicts, and updates the local synchronization state. |

These examples demonstrate that the distinction applies equally to
user-initiated actions, externally triggered events, and persistent system
characteristics.

When a subject crosses multiple perspectives, each document should describe the
aspects relevant to its own directory and refer to other documents as necessary
for additional context.

### Maintenance and relationships with other Atlas documents

The Application Design is a living description of the application and must be
kept up to date as the application's design evolves. Changes to functionality,
interface behavior, data structures, or internal mechanisms should be reflected
in the relevant design documents.

The scope of the Application Design is limited to the intended design and the
application's established current design. The intended design takes precedence
wherever the two differ and may include functionality or technical mechanisms
that are still pending. The Atlas's record of implementation history comes
solely from contemporaneous entries in the [Work Log](#work-log). Descriptions
of past or superseded implementations of the application are excluded from the
Application Design.

During each development phase, the Application Design serves as the blueprint
for implementing planned work. Established design decisions that emerge during
implementation are added when they have yet to be documented.

The Application Design and the [Development Plan](#development-plan) should
normally correspond in both directions. Each pending element of the intended
application should be covered by one or more phases. Each phase that introduces
or changes application behavior or structure should have a corresponding
description in the Application Design. This correspondence concerns the work and
its intended outcome. A single phase may draw on several design documents, and
several phases may realize different parts of a single design.

The two descriptions may be drafted in either order and may temporarily be
incomplete. A phase may also explicitly [defer a
decision](#phase-scope-and-deferred-decisions) until execution. Established
design remains in the Application Design after completed phases are removed.
Work confined to project organization or tooling may refer to [Project
Conventions](#project-conventions) or be fully described by the phase itself.

An unexplained gap in either direction often indicates that a proposal belongs
in the [Scratchpad](#scratchpad). AI agents should follow [Reconciling design
and planned work](#reconciling-design-and-planned-work) when the intended
placement is unclear.

Where a phase calls for a temporary implementation, the temporary approach is
described in the relevant Development Plan phase. The intended design defines
the target for that work. The relevant Development Plan phases also provide
context for design elements that are still pending.

## Development Plan

The numbered entries in `development-plan/` define the intended order, scope,
and constraints of development work. The sequence extends as far as
implementation is reasonably anticipated, the objectives and boundaries of each
phase are sufficiently clear, and its position in the sequence is meaningful.
This planning horizon depends on the work rather than a fixed period of time.
Later phases may be less detailed than imminent ones.

### Phase scope and deferred decisions

A phase identifies the work eligible for implementation at that point in the
sequence. It may specify which parts of the intended design are to be completed,
implemented partially, simulated, prepared for later use, or left untouched. A
complete design may therefore extend beyond the scope of the current phase. AI
agents follow the authorization rules in [Implementation
scope](#implementation-scope).

A phase may identify questions to analyze and decisions to make during
execution, including details of the Application Design or Project Conventions.
For example, a phase may call for selecting a persistence mechanism once the
preceding phases establish the application's data access requirements. The
choice remains open until that point. The resulting decision belongs in the
relevant document in `internals/`. Similarly, a phase introducing localized
resources may provide for defining their organization in `project-conventions/`.

### Hierarchy and naming

The numbered hierarchy represents development phases and subphases:

- A directory represents a composite phase that groups multiple subordinate
  phases or subphases.
- A Markdown document represents a terminal phase or subphase, describing the
  development work at the most specific level of the plan.

All phase entries are prefixed with a two-digit sequential number, followed by a
hyphen and a descriptive name. Numbering starts at `01` and increments by one
within each directory, regardless of the nesting depth. Each directory therefore
has its own independent sequence.

![Numbered phase directories, 01-&lt;phase-name&gt;/ and 02-&lt;phase-name&gt;/](assets/svg/phase-directories.svg)

or:

![Numbered subphase documents, 01-&lt;subphase-name&gt;.md and 02-&lt;subphase-name&gt;.md](assets/svg/subphase-files.svg)

The numeric prefix represents the intended chronological execution order among
sibling entries. It is not a globally unique identifier, a priority score, or a
numbering scheme shared across different directories.

The planned sequence follows the numbered entries at each level and places a
composite phase's subphases before its next sibling phase.

### Directory overviews

The `development-plan/` root and each numbered phase directory may contain a
special Markdown document named `00-overview.md`.

This document describes the containing directory and the phase or collection of
phases it represents as a whole. It may provide general context, objectives,
scope, or other information that applies across its subordinate entries.

The `00` prefix is reserved for this purpose. An overview is not an executable
development phase and does not participate in the chronological sequence, which
always starts at `01`.

Overview documents are optional and may appear at any depth of the hierarchy.

### Status sections

Each terminal phase document and each `00-overview.md`, including the root
overview when present, starts with a document title followed by `## Status` as
its first section.

The Status section briefly summarizes what has been completed, what is in
progress, and what remains within the scope of the document. It records the
current state at the level of detail appropriate to the phase or overview. A
single sentence such as “Implementation has not started” is sufficient when no
implementation work has been completed and none is in progress.

For example, a terminal phase document could begin as follows.

```markdown
# Build the Settings Interface

## Status

The settings screen is in place. Editing preferences is in progress.
Resetting preferences remains pending.
```

### Homogeneous directory contents

At each level, numbered entries must be **either phase directories or terminal
phase Markdown documents, never a mixture of the two**. Either form may coexist
with the optional `00-overview.md`.

This restriction applies independently to each directory. Different branches may
have different depths, and one directory may contain terminal phases while
another contains composite phases.

The restriction preserves the chronological readability of the numbered plan in
file managers and repository explorers that display directories separately from
files. Mixing phase directories and phase documents among siblings could cause
the displayed order to contradict the intended execution order, regardless of
their numeric prefixes.

The displayed position of `00-overview.md` has no effect on the chronology.

If a phase needs to coexist with composite phases, it must be represented by a
directory with its own terminal phase document rather than by a Markdown
document directly alongside the other phase directories.

### Example

The following illustrative Development Plan represents three major phases of a
mobile application project: user interface development, backend development, and
online connectivity.

![Development Plan with three numbered phases for user interface, backend, and online connectivity](assets/svg/development-plan.svg)

The example illustrates the independent numbering of sibling entries, the
distinction between composite and terminal phases, the optional presence of
overview documents, and the possibility of branches with different nesting
depths. The specific phases and subphases are project-dependent and are not part
of the standard structure.

### Maintenance and lookup

The numbered sequence grows as more work becomes concrete. Upcoming phases may
be refined as requirements evolve.

The Development Plan may be pruned as phases are completed. Retention of a
completed phase is recommended only while the source code still contains
temporary implementations introduced by that phase. When a completed phase is
retained for this reason, its [Status section](#status-sections) should
explicitly state why the phase remains in the plan and identify the temporary
implementations still in place. Removal is recommended once the affected source
code has reached a stable state that substantially matches the relevant
Application Design.

The following conventions apply when looking up work in the numbered plan.

1. The directory's `00-overview.md`, if present, provides the overall context.
2. Numbered phase entries are read in ascending order.
3. The same reading order applies at each level of a composite phase, with
   overview documents providing context where available.
4. Terminal phase documents describe specific development work.
5. Relevant Application Design documents explain the features, interfaces, data
   structures, and technical behavior on which phases depend.

The numeric order expresses the planned sequence of work. [Status
sections](#status-sections) in terminal phases and overviews record current
progress.

## Project Conventions

The optional `project-conventions/` directory defines the rules that govern the
organization, naming, formatting, and contents of the files used to build and
maintain the project. These rules apply both across files and within individual
files. This is different from
[`CUSTOMIZE.md`](#project-specific-customizations-and-exceptions), which defines
project-specific changes and exceptions to the Atlas specification.

Conventions are stated impersonally as requirements for the project,
independently of when they were established or how consistently existing files
follow them. For example, “Each module keeps its localized strings in a
dedicated resources directory.” The requirement applies even if some modules
still store strings elsewhere. Existing inconsistencies do not change the
convention or establish exceptions.

### Scope and organization

The directory may cover as few or as many subjects as the project requires.
Descriptive, unnumbered files and subdirectories may be freely combined by
subject. No particular document, subdivision, or template is required.

Appropriate subjects include:[^examples]

- Repository layout, division into modules and packages, internal module
  structure, dependency boundaries, and rules for creating files and modules.
- Names of files, directories, and code elements.
- Distribution of responsibilities across source files, classes, and functions,
  and the grouping and ordering of declarations within a file.
- Code formatting, programming practices, comments, and documentation, including
  rules specific to a language, platform, or framework.
- Placement and organization of resources, including images, icons, fonts,
  translations, and other assets.
- Placement and organization of tests and generated files.
- Organization and contents of configuration files, build scripts, debugging
  configurations, and files used by development tools.

For example, a project may document only its source code and resource
conventions.

![Project Conventions with a source-code directory containing documentation.md and formatting.md, alongside resources.md](assets/svg/project-conventions.svg)

Where the directory is absent or leaves a subject uncovered, common conventions
for the project type, language, platform, and framework apply. Consistent local
practice can guide the choice among applicable conventions. AI agents should
follow [Applying project conventions](#applying-project-conventions).

## Work Log

The `work-log/` directory preserves development context across tasks and
sessions. Entries record changes as they are made or when the corresponding unit
of work is complete.

### What qualifies for an entry

A unit of work qualifies only if it changes the project's contents or structure,
the repository's branch topology, or existing commit history. Project changes
include edits to source code, resources, configuration, tests, and documentation
such as the Application Design, Development Plan, and Project Conventions.
Writing a log entry cannot itself justify an entry.

Edits to [Scratchpad](#scratchpad) content are excluded from the Work Log. Each
idea carries its own [timestamps](#idea-timestamps). When a task also changes
other parts of the project, only the independently qualifying work is recorded.
For example, adopting a proposed layout in the Application Design qualifies,
while revising the original Scratchpad note does not.

Read-only inspections, status checks, verification runs, analysis, and
discussions that leave the project and repository unchanged are excluded. For
example, reviewing a design alone produces no entry. Revising the design
document as a result of that review qualifies.

Ordinary commits and pushes that simply append or publish work on an existing
branch receive no separate entry. The underlying project change is recorded
once. A Git operation qualifies in its own right when it changes which branches
exist or how they relate to one another, or rewrites existing commits. Examples
include creating or deleting a branch, merging divergent branches, amending a
commit, and pushing a rewritten history that replaces earlier commits on the
remote.

Scratchpad edits and the Git operations used to integrate them are separate
units of work. A change to branch topology or a rewrite of existing commits
requires its own entry even when its sole purpose is to integrate Scratchpad
edits. For example, a rebase that rewrites feature commits solely to bring in
updated notes is recorded in the Work Log. The entry describes the rebase and
leaves out the edits to the notes.

### When to include an entry

Each tracked entry belongs in the first commit that can record the change it
describes. When a commit itself completes a qualifying Git operation, it
includes the entry for that operation. For example, a merge entry is drafted
in the past tense on the assumption that the merge will succeed. It becomes
part of the record when the merge commit is created.

When an operation has no commit of its own, a dedicated commit on the affected
branch should record it immediately whenever practical. For branch creation,
this is the first commit on the new branch. For a rebase, it is the first new
commit on the rebased branch after the rebase completes. Commits replayed
during the rebase do not carry the entry for that rebase. If a dedicated
commit is impractical, the entry belongs in the next new commit on the
affected branch.

A dedicated commit includes only the entry for the operation, subject to the
[main branch publication rules](#publishing-to-the-main-branch). Committing
the entry does not itself require another entry.

### Branch hierarchy

The `work-log/` directory contains subdirectories representing Git branches and
their historical derivation relationships. A root branch is represented directly
under `work-log/`. A branch derived from another branch is represented within
the directory corresponding to its parent branch.

Each Git branch name is represented by a single directory name. Slashes within
the branch name are replaced with `~`. Each other character disallowed in
directory names on the project's supported filesystems is replaced with `_`.
Directory boundaries represent historical branch derivation relationships.

For example, `feature/login|fallback` is represented as `feature~login_fallback`
when a supported filesystem disallows `|` in directory names.

For example, if `feature/authentication` is derived from `main`, `login` is
derived from `feature/authentication`, and `codex/fix-validation` is derived
from `login`, the Work Log may be organized as follows:

![Work Log from main through feature~authentication, login, and codex~fix-validation, each with a timestamped entry](assets/svg/branch-hierarchy.svg)

A branch directory in `work-log/` may contain both Markdown entries and
subdirectories representing subsequent branch paths.

Each qualifying unit of work is recorded in a brief Markdown entry under
`work-log/` in the directory corresponding to the branch and derivation context
in which that work took place.

### Log entry filenames

Each filename begins with the entry's UTC timestamp, in the format
`YYYY_MM_DD, HH_mm_ssZ`. The `Z` marks the time as UTC. By default, the
timestamp records when the entry was written.

A space separates the UTC time from the parenthesized local time field
`(±HH_MM = HH_mm_ss)`. Inside the parentheses, an equals sign with one space on
each side separates the system's UTC offset at that instant from the
corresponding local time. The offset begins with a literal `+` or `-`, followed
by two digits for hours, an underscore, and two digits for minutes. For example,
`+01_00` means one hour ahead of UTC. A zero offset is written as `+00_00`.

One or more short titles follow the local time field, with `.md` at the end of
the filename. A comma and one space separate the date from the UTC time and
precede each title. Each title is a concise English phrase with spaces between
words. Multiple titles can identify distinct changes made in the same unit of
work. The entry itself provides the details.

For example:

![Three timestamped Markdown filenames with local offsets and one or more titles](assets/svg/work-log-filenames.svg)

<!--
DO NOT EVER remove the formulation "In the unlikely event", unless of course the
whole sentence is removed
-->
Sorting by filename orders entries chronologically by their UTC timestamps
across all local offsets. In the unlikely event that multiple entries would have
the same filename, each entry receives a distinct uppercase letter, starting
with `A` and continuing in alphabetical order. This includes any existing entry
with the unsuffixed filename. Either entry in a two-way collision may receive
`A`. A space and the assigned letter appear immediately after the closing
parenthesis, before the comma.

A two-way collision produces these filenames.

![Identical log entry filenames distinguished by A and B after the local time](assets/svg/filename-collision.svg)

### Log entry content

Each entry records only work completed by the time it enters the log. It should
briefly describe what was done, its purpose if known, and any relevant changes
or context that would help someone understand or resume the work. No mandatory
internal heading structure or metadata schema is imposed. Entries should omit
source-code diffs and session transcripts and include relevant cross-references
where helpful.

Descriptions of planned work belong in the [Development
Plan](#development-plan). When planned work is relevant to a log entry, a
reference to the corresponding Development Plan phase provides the details. An
entry may briefly identify a pending task when the work recorded in that entry
laid the groundwork for it.

Log entries need not correspond one-to-one with Git commits. A unit of work
may span multiple commits, several units may be included in one commit, and
work may be documented even if it does not produce a commit. Entries need no
commit hash. This separation allows individual work steps to remain
available even when Git commits are squashed, provided the log files themselves
are preserved.

### Rebases and historical branch contexts

The hierarchy represents historical branch contexts in addition to the current
Git branch topology. When a branch is rebased onto a different parent branch,
existing entries stay at their original paths, and subsequent entries are added
under the path corresponding to the new derivation context.

An entry for a completed rebase records the original and resulting branch
contexts under the resulting branch path. A separate entry under the original
path is appropriate only when preparation independently [qualifies for an
entry](#what-qualifies-for-an-entry). Identifying the current parent and the
intended target alone requires no entry.

In the example below, `authentication` initially derives from `main`. The
`update imports` entry records changes to imports made in preparation for the
new module layout. The `rebased` entry under
`development/authentication/` can say “Rebased `authentication` from `main` onto
`development`.”

![Work Log preserves authentication entries under main and records subsequent entries under development/authentication](assets/svg/rebase.svg)

A rebase alone leaves earlier entries intact and exclusively at their original
paths. Deleting a Git branch does not automatically require deleting its
corresponding log entries.

### Maintenance and retention

During ordinary development, the Work Log is maintained by appending new
entries. Timestamps establish chronological order. Entry age alone imposes no
retention limit. Once written, an entry preserves the record of its original
unit of work. Its content may be amended only to document work from that same
unit that was originally omitted. Work performed later is recorded in a new
entry. Planned work is documented in the Development Plan.

Outside the [main branch publication rules](#publishing-to-the-main-branch),
each project determines when older or irrelevant entries may be removed. AI
agents should follow the procedure in [Recording completed
requests](#recording-completed-requests) when adding or amending log entries.

Projects that need the Work Log to persist across clones, merges, and squashes
must configure their version-control rules to track log entries. Removing
tracked log entries reduces their presence in the current working tree but does
not by itself remove their earlier versions from Git's stored history.

### Publishing to the main branch

Before a commit is pushed to the project's [main branch](#terminology), its
`work-log/` snapshot should contain only entries documenting the work that
produced the changes introduced by that commit. Entries already published in
earlier commits on the main branch should be removed from the outgoing snapshot.
Earlier commits retain their original entries. When the only content changes are
Scratchpad edits, the snapshot retains only entries for independently qualifying
repository operations associated with that commit, if any.

This rule applies separately to each main branch commit, including when several
are pushed together. Relevance depends on the work that contributed to the
result, regardless of the source branches, original commit boundaries, or method
of integration. Prior publication on a different branch alone does not
disqualify an entry.

The outgoing snapshot may retain, combine, or split entries to reflect the work
included in each resulting commit. Unrelated work and discarded changes that did
not contribute to the result are excluded. Intermediate steps that contributed
to the result remain relevant even when their effects are no longer visible in
the final diff. These adjustments apply only to the outgoing copies. Original
entries in published commits remain intact.

For example, a source branch may contain entries for a login fix and a settings
redesign. A cherry-pick that brings only the login fix to the main branch should
include the relevant login entries and omit the settings entries. If a single
source entry covers both changes, the destination entry should describe only the
work carried over. The source branch's entry remains intact.

A squash merge may bring together a temporary implementation, its permanent
replacement, and the removal of the temporary code. All three entries may remain
in the resulting commit because they document successive steps toward the same
outcome.

AI agents should follow [Preparing main branch
commits](#preparing-main-branch-commits).

### Lookup

The relevant branch directory in `work-log/` is the starting point for
recovering development context. Entries are ordered by the UTC timestamps at the
start of their filenames, and the latest entries are the primary reference when
work resumes. Earlier main branch commits preserve the entries published with
each change. Earlier derivation paths after a rebase and related branch
directories may provide additional context. The Development Plan, Application
Design, and source code provide context for planned work, intended behavior, and
actual implementation, respectively.

## Scratchpad

The optional `project-atlas/_scratchpad/` directory holds draft material
about any aspect of the project. The leading underscore distinguishes this
material from established project documentation and places the directory first
in the Atlas diagrams. Material may stay here indefinitely, even if it never
leads to a decision or a development phase.

The Scratchpad may contain rough notes, brainstorming, open questions,
experiments, drafts, or detailed proposals. Mutually incompatible alternatives
can coexist. For example, a single note might compare two navigation layouts,
sketch a possible naming convention, and list questions about both.

Apart from the reserved location and decision record for [scrapped
ideas](#scrapped-ideas), internal organization is free within the general Atlas
naming conventions. Files and directories may coexist at any depth. Related
material may be grouped by subject, and unrelated fragments may share a
document. The placement of [idea timestamps](#idea-timestamps) is flexible.
There is no general requirement for a template, minimum level of detail, status
tracking, or review process.

![Scratchpad with a scrapped online-only login proposal, collaboration notes, miscellaneous thoughts, and open questions](assets/svg/scratchpad.svg)

Scratchpad material carries no authority over the Application Design,
Development Plan, or Project Conventions. Inclusion establishes no priority,
commitment, or authorization to implement. Once a decision is made, the relevant
Atlas documents describe the outcome. For example, a selected layout belongs in
`application-design/ui/`, its planned implementation in `development-plan/`, and
any adopted naming rule in `project-conventions/`. Other alternatives may remain
in `_scratchpad/`.

### Idea timestamps

Each idea in a Scratchpad Markdown document includes its creation timestamp and,
once revised, the timestamp of its latest revision. A document devoted to one
idea may place these timestamps at the top. In a collection, they appear
alongside each idea so that editing one leaves the others' timestamps unchanged.

Each timestamp group starts with its label and a colon on a line of its own.
A two-item bulleted list follows on the next line. Both values represent the
same instant in ISO 8601 format. The first gives UTC with the `Z` suffix. The
second gives the local time and numeric UTC offset in effect on the device
where the event occurred. A blank line separates consecutive groups.

For example, an idea created and later revised on devices in different time
zones might read as follows.

```markdown
### Shared workspaces

Created:
- UTC: 2026-12-06T09:30:00Z
- Local: 2026-12-06T10:30:00+01:00

Updated:
- UTC: 2026-12-08T14:15:00Z
- Local: 2026-12-08T09:15:00-05:00

Could guests comment on a shared workspace without joining it?
```

The timestamps reflect edits to the idea itself, independently of when the file
is committed, moved, or merged. AI agents should follow [Maintaining the
Scratchpad](#maintaining-the-scratchpad).

### Scrapped ideas

An idea is scrapped only when the user explicitly rejects it. Deferring a
decision or choosing another proposal leaves the remaining alternatives open
unless the user says otherwise.

Scrapped ideas move to `_scratchpad/_scrapped/`, created when needed. The
directory retains the organizational freedom of `_scratchpad/`. If a document
contains several ideas, only the rejected idea moves into a separate document.
The others and their timestamps remain unchanged. The move preserves the full
original content, illustrations, and associated resources. Relative links are
updated so that shared resources remain accessible from every document that uses
them.

Each scrapped idea begins with a `## Why it was scrapped` section immediately
after its title. The section records the reasons for the decision and a
`Scrapped` timestamp in the [same UTC and local format](#idea-timestamps).
It records when the user rejected the idea. The decision leaves `Created` and
`Updated` unchanged.

For example, `_scrapped/online-only-login.md` might begin as follows.

```markdown
# Online-only login

## Why it was scrapped

Scrapped:
- UTC: 2026-12-24T18:35:00Z
- Local: 2026-12-24T19:35:00+01:00

Requiring a connection at every sign-in would prevent field staff from
opening the application offline.

## Original idea

Created:
- UTC: 2026-12-06T09:30:00Z
- Local: 2026-12-06T10:30:00+01:00

Updated:
- UTC: 2026-12-08T14:15:00Z
- Local: 2026-12-08T09:15:00-05:00

Validate credentials with the remote service at every sign-in.
```

When a single decision covers an entire directory, the directory moves as a
unit. A dedicated Markdown document may hold the shared reasons and timestamp.
In that case, the opening `## Why it was scrapped` section of every other
Markdown document in the directory and its subdirectories links directly to the
shared explanation.

A rejection stands unless the user changes it. Only the user may explicitly flag
an idea for future review, for example when a limitation of an external
technology might change. The decision section records the condition for review.
The idea remains in `_scrapped/` until the user reverses the decision. AI agents
should follow [Handling scrapped ideas](#handling-scrapped-ideas).

## Cross-references

Any Atlas document may link to any other, within or across sections, to clarify
relationships, provide context, or avoid duplication. This includes Work Log
entries, Scratchpad notes, and `CUSTOMIZE.md`.

Cross-references may connect:[^examples]

- Documents within the same thematic area or development phase.
- UI descriptions at different levels of abstraction, such as a workflow and a
  shared dialog used during one of its steps.
- Different Application Design perspectives, such as a document in `ui/`
  referring to an authentication mechanism described in `internals/`.
- Development Plan phases to the Application Design documents that define the
  functionality being developed.
- Application Design documents to the Development Plan phases relevant to their
  realization.
- Project Conventions to the development phases in which those conventions
  apply.
- Work Log entries to relevant phases, designs, conventions, or other log
  entries.
- Scratchpad notes to related designs, phases, conventions, or alternatives. A
  reference to a proposal does not imply its adoption.
- Exceptions in `CUSTOMIZE.md` to examples of their application in the Atlas.

Cross-references to other Project Atlas documents use descriptive Markdown links
with relative paths. Links should identify the referenced subject clearly and
remain valid when the Project Atlas is accessed from another environment.

Cross-references supplement the hierarchical structure without changing the
responsibility of the linked documents or the execution order of the Development
Plan.

## Project-specific customizations and exceptions

The optional `project-atlas/CUSTOMIZE.md` document defines project-specific
customizations and exceptions to the Project Atlas specification.

Customizations and exceptions may apply to any part of the Atlas, including
relationships across sections. The file can document additions such as a
recurring document type, a naming convention within a particular directory, or a
requirement to link related documents. It can also record explicit exceptions
that modify, override, or waive a rule of this specification for the project.

When present, `CUSTOMIZE.md` is the first reference for applying conventions and
locating information in the Project Atlas. Where an exception conflicts with
this specification, it takes precedence within that scope. If `CUSTOMIZE.md` is
absent or empty, this specification applies as written.

## Navigation guide

The appropriate entry point depends on the information being sought:

| Information needed | Entry point |
| --- | --- |
| What the application offers, which problems it solves, and what prospective users can expect | `application-design/overview/` |
| What users see, how they interact with the interface, and what observable responses occur | `application-design/ui/` |
| How the system receives and responds to inputs or events, manages data, and communicates | `application-design/internals/` |
| What work is planned and in what order | Numbered entries in `development-plan/` |
| What a phase covers, what it limits or excludes, and which decisions it defers until execution | Its numbered entry and relevant enclosing overviews |
| General context for a composite development phase | Its `00-overview.md`, if present |
| How a design element relates to its planned realization | The relevant Application Design documents and Development Plan phases together |
| How source code, resources, configuration, build, and debugging files are organized, named, and formatted | `project-conventions/`, when present |
| What changed in the project or repository and how to recover the context | `work-log/`, following the [branch paths and timestamps](#lookup) |
| Where to find draft material and when an idea was created or revised | [Idea timestamps](#idea-timestamps) in `_scratchpad/` Markdown documents, when present |
| Why an idea was scrapped and whether it may be reconsidered | [Scrapped ideas](#scrapped-ideas) in `_scratchpad/_scrapped/` |
| How documents in different sections relate to one another | [Cross-references](#cross-references) in the relevant documents |
| Which customizations and exceptions apply to the Atlas itself | `CUSTOMIZE.md`, when present |

For an unfamiliar project, the starting point is `CUSTOMIZE.md` when present,
followed by `application-design/overview/`. The Development Plan and the
relevant design perspectives provide further context according to the task.

The commit history can help trace a change to the commits that introduced it.
The `work-log/` snapshot in each of those commits can provide details about
the work behind the change, even when the corresponding entries are no longer
present in the current log.

The Project Atlas provides the descriptive and design context needed to
interpret the project. Source code and other available implementation evidence
establish which design elements are operational and how they behave.

## Instructions for AI agents

### Using the Project Atlas

Use the [terminology](#terminology) and the context of the request to
distinguish between the specification and the project's own Atlas. If the
distinction matters and the intended meaning remains unclear, ask the user which
one they mean before proceeding.

If present, consult `CUSTOMIZE.md` before applying conventions or looking up
information in the Project Atlas.

When investigating a specific subject, use descriptive directory and file names
to locate the relevant documents and follow relevant cross-references. There is
no requirement to read the entire Project Atlas sequentially unless the task
calls for a comprehensive understanding of the project.

### Applying project conventions

Consult the relevant [Project Conventions](#project-conventions) before creating
or changing project files. Follow documented rules even where existing files are
inconsistent. Do not infer exceptions or rewrite conventions to match existing
files unless the user explicitly directs you to do so. For uncovered subjects,
follow common conventions for the project type and technology in use.

State conventions impersonally without recounting their origins or qualifying
them according to current compliance.

When the user first defines project conventions, whether partially or in full,
treat documenting the rules and adapting existing files as separate tasks. If
the user has left the timing open, you may ask whether they want existing files
brought into compliance now. Limit changes to the work the user has authorized.

### Reconciling design and planned work

Check for [correspondence between design and planned
work](#maintenance-and-relationships-with-other-atlas-documents) when adding or
revising either description. Allow the user to describe them in either order
across several messages. Account for completed work, temporary measures,
organizational tasks, and explicitly deferred decisions before treating a
missing counterpart as a gap.

If the user's intent remains unclear, ask whether they intend to supply the
missing description or would prefer to keep the proposal in the
[Scratchpad](#scratchpad). Do not invent the missing description or move
material automatically.

### Implementation scope

Begin or continue implementation only within the scope explicitly authorized by
the user. This applies to work documented in either the Application Design or
the Development Plan. The user may authorize one or more phases, subphases, or
specific parts of them. Once the authorized work is complete, wait for the user
to authorize any further work, including the next phase or the remainder of a
partially authorized phase.

Use the user's request to determine the authorized scope and the [Application
Design](#application-design) to establish intended behavior. Use the relevant
[Development Plan](#development-plan) entries to determine where the work fits
in the planned sequence, and follow that sequence within the authorized scope.

Respect the phase's limits even when the Application Design describes a more
complete result. Leave excluded work pending and preserve any required temporary
or partial behavior.

### Resolving deferred decisions

Identify [decisions explicitly deferred](#phase-scope-and-deferred-decisions) to
the authorized work. Treat these as questions to resolve during execution.
Analyze them at the specified point and decide only within the discretion the
user has granted. Ask the user when a choice requires their input. Record
settled decisions in the relevant Application Design or Project Conventions
documents and reflect progress in the phase and affected overviews.

### Discrepancies with the plan or design

If the requested work falls outside the scope of the current Development Plan
phase or conflicts with the design documented in the Project Atlas, explain the
discrepancy to the user and wait for their decision before proceeding, unless
the request itself explicitly instructs you to disregard that discrepancy.
This applies to any part of the application, including the user interface and
backend. The user may choose to revise the relevant documentation or explicitly
authorize the requested implementation despite the discrepancy.

### Development context and implementation status

Use the [Work Log](#work-log) to recover development context across tasks and
sessions. If relevant entries are missing from the current log, check the
`work-log/` snapshots in the commits that introduced the changes. Under the
[main branch publication rules](#publishing-to-the-main-branch), later commits
remove previously published entries from their own snapshots.

When implementation status matters, verify it using the available development
and implementation evidence.

Update the [Status section](#status-sections) of each affected terminal phase
document when work starts, is completed, or otherwise changes state. Update any
enclosing overview whose progress summary changes as a result.

### Recording completed requests

Apply the [entry criteria](#what-qualifies-for-an-entry) to the actual outcome
of each request. Skip the entry entirely if nothing qualifies. Exclude edits to
Scratchpad content. Assess each Git operation separately and record any change
to branch topology or rewrite of existing commits, even if the operation solely
integrates Scratchpad edits. Do not add entries for routine commits or pushes of
work already recorded.

Apply the user's standing instructions and current request separately to
commits and pushes, including dedicated Work Log commits and their pushes.
Permission to commit does not imply permission to push. If the user has given
no instructions for an action, explain what you intend to do, ask for approval,
and wait for it before proceeding with that action.

Follow the timing the user specifies for each action. If instructed to commit
or push every change as soon as possible, perform the specified action
automatically as soon as it is ready. For example, if the user requires
immediate commits but has given no instructions about pushes, commit without
waiting and ask before pushing.

Follow the [entry timing rules](#when-to-include-an-entry) subject to the user's
instructions. Prepare a draft before a qualifying Git operation. After creating
a branch or completing a rebase, verify the resulting branch path and finalize
the entry. Whenever practical and compatible with the user's standing
instructions, make a dedicated commit on that branch immediately afterward.
Leave unrelated staged and unstaged changes intact and out of the commit.
Never insert the rebase entry into a replayed commit.

When a merge will produce a merge commit, draft the entry as though the merge
had succeeded and include it in that commit. If the attempt fails, keep the
draft out of the log. Update it to reflect the actual result before committing
a successful retry, or discard it if the merge is abandoned. Record any
independently qualifying changes from failed attempts or retries in separate
entries.

Automatically create one Markdown entry for each qualifying unit of work in the
[Work Log](#work-log). Follow the [branch hierarchy](#branch-hierarchy) and
[filename conventions](#log-entry-filenames). Use the instant the change was
completed for the UTC timestamp and include the system's local time and offset
for that same instant. If the entry must be included before the operation
finishes, use the time the entry is finalized for inclusion in the commit.

Follow the [log entry content rules](#log-entry-content). Briefly summarize only
the work already performed, including what changed, how, and its purpose if
known. Refer to the relevant Development Plan phase for details of planned work.
Mention a pending task in passing only if the completed work prepared for it.
Omit lists of modified files, line numbers, code snippets, and diffs. Git can
provide those details where changes are tracked.

Follow the [maintenance and retention rules](#maintenance-and-retention).
Preserve the content of existing entries. Amend an entry only to add omitted
work from the unit of work it originally recorded when requested by the user.
Record work performed later in a new entry and keep descriptions of planned work
in the Development Plan.

For a login screen redesign, an entry could say, “Moved the email and password
fields into a single column and added a visible label above each field.”

### Maintaining the Scratchpad

Treat the contents of the [Scratchpad](#scratchpad) as draft material. Do not
infer approval or authorization from their presence or from links to them.
Preserve notes unless the user authorizes their removal. Neither age nor the
leading underscore makes them disposable.

Add a [creation timestamp](#idea-timestamps) to each new idea. When revising an
idea, preserve its creation time and set its latest revision time. Leave the
timestamps of other ideas in the same file unchanged. If an older note has no
reliable creation time, leave it unknown. Do not use the time of a file move,
commit, or merge as a substitute.

Record both UTC and local time for each `Created`, `Updated`, and `Scrapped`
event. Preserve the original local time and offset for earlier events, even
when editing on another device. If a past offset is unknown, do not infer it
from the current device.

When practical, propose a separate commit for Scratchpad changes, preferably on
a dedicated branch based on the project's main branch. Discuss the changes with
the user first. Confirm which notes are final for this update and whether the
user wants to integrate them immediately. Finalizing the wording of a note does
not authorize implementation of the idea.

Do not start this workflow automatically. Identify the actual main branch and
current working branch, explain the proposed sequence, and obtain the user's
approval for the Git operations before proceeding.

1. Isolate the agreed Scratchpad changes from unrelated work and commit them
   separately on the agreed branch.
2. Integrate the update into the main branch as soon as the notes are finalized,
   following the [main branch publication
   rules](#publishing-to-the-main-branch).
3. Once integration is confirmed, rebase the current work onto the updated main
   branch if the user approved that step. If this would rewrite published
   commits, stop and discuss the consequences and alternatives with the user
   before proceeding.

#### Handling scrapped ideas

Move an idea to `_scratchpad/_scrapped/` only on the user's explicit decision.
Follow [Scrapped ideas](#scrapped-ideas) when recording the decision, preserving
the original material, and updating links. If the reasons are unclear, ask the
user instead of inferring them. Mark an idea for future review only at the
user's explicit request.

Before proposing a solution, check `_scratchpad/_scrapped/` for similar ideas
and read the relevant reasons, including any linked explanation. Do not revive a
scrapped proposal on your own. If the user requests reconsideration or an
explicitly recorded review condition is met, explain what has changed and how it
affects the original reasons before proposing the idea again. Leave the decision
to the user.

### Preparing main branch commits

> [!CAUTION]
> **Never rewrite published Git history to prepare or correct Work Log
> entries.** This applies to every branch, including source branches. If
> compliance would require replacing a published commit, **stop before
> pushing**, explain the conflict to the user, and ask how to proceed. Do not
> force-push, even with `--force-with-lease`.

Apply the [main branch publication rules](#publishing-to-the-main-branch) when
assembling each commit destined for the main branch. Compare its changes with
the preceding main branch state and inspect the entire outgoing `work-log/`
tree, including nested branch paths. Consult relevant source entries even if the
integration did not carry them over automatically.

Exclude work already published on the main branch and work unrelated to the
result. Preserve relevant intermediate steps. Where necessary, combine or split
entries in the outgoing snapshot while leaving the originals intact. Do not
create an entry solely for this cleanup.

Before pushing, verify each outgoing main branch commit individually. A cleanup
in a later commit leaves the earlier snapshot unchanged.

[^examples]: This list provides examples and is not exhaustive.

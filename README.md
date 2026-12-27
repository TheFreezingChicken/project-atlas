# Project Atlas

This repository provides a reusable specification for creating and managing a
Project Atlas, a continuously maintained body of documentation mapping several
functional and organizational aspects of a software project, for human
developers and AI agents.

Unlike some projects with similar goals, Project Atlas is designed to stay
lightweight, largely AI-agnostic, and almost entirely text-based. Requests and
suggestions to add MCP servers, complex tooling, or similar features will
likely be declined to keep the specification simple and avoid unnecessary
clutter in projects that use it. If you need more, you're welcome to fork this
repository and extend it to suit your needs under the terms of the
[Apache License 2.0](LICENSE).

## Versioning

This repository follows [Semantic Versioning](https://semver.org/). All
`0.x` releases are unstable and may introduce breaking changes. The first
stable release will be `1.0.0`.

## Structure in your project

The [structural specification](index.md) defines the following directories under
`project-atlas/` at the root of your project's repository.

- `project-atlas/application-design/overview/`<br>
  What the application offers.
- `project-atlas/application-design/ui/`<br>
  What the user experiences.
- `project-atlas/application-design/internals/`<br>
  How the system operates.
- `project-atlas/development-plan/`<br>
  Numbered development phases and subphases defining the order, scope, and
  constraints of planned work.
- `project-atlas/project-conventions/` (optional)<br>
  Rules for organizing, naming, and formatting source code, resources, and other
  project files.
- `project-atlas/work-log/`<br>
  Timestamped entries for project changes, stored directly in this directory.
  Entries accumulate on secondary branches. Each main branch commit keeps
  only the entries for the work it introduces. Scratchpad edits and version
  control operations are excluded.
- `project-atlas/_scratchpad/` (optional)<br>
  Freely organized notes, drafts, questions, and alternatives, with timestamps
  for each idea and a changelog at the end of each Markdown document. Explicitly
  rejected ideas and their reasons are kept in `_scratchpad/_scrapped/`.

## Recommended Usage

1. Fork this repository to maintain your own reusable version of the structural
   specification (optional).
2. In each project that needs a Project Atlas, add this repository or your fork
   as a Git submodule to keep it linked to a shared version.
3. Tell your AI agents where to find `index.md` so they can read how the Project
   Atlas is organized and maintained.
4. Set up the Project Atlas based on the project's stage.
   - **Existing project**<br>
     Ask your AI agent to analyze the project and populate the Atlas with what
     is already in place. Include any planned changes you already know about
     where relevant, and identify them as planned.
   - **New project**<br>
     Before development begins, create the initial directory structure manually
     or ask your AI agent to generate it so the Atlas is ready for future work.
5. Create `project-atlas/CUSTOMIZE.md` to define project-specific customizations
   and exceptions to the Atlas specification (optional).
6. Have fun and build cool things! 😎

# Project Atlas

This repository provides a reusable specification for creating and managing a Project Atlas, a continuously maintained body of documentation mapping a software project's functionality, design, conventions, development plan, and recent work for human developers and AI agents.

## Structure in your project

The [structural specification](index.md) defines the following directories under `project-atlas/` at the root of your project's repository.

- `project-atlas/application-design/overview/` — What the application offers.
- `project-atlas/application-design/ui/` — What the user experiences.
- `project-atlas/application-design/internals/` — How the system operates.
- `project-atlas/project-conventions/` (optional) — Rules for organizing, naming, and formatting source code, resources, and other project files.
- `project-atlas/development-plan/` — Numbered development phases and subphases defining the order, scope, and constraints of planned work.
- `project-atlas/development-plan/ideas/` (optional) — Freely organized notes, alternatives, and possibilities outside the planned sequence.
- `project-atlas/recent-history/` — Recent changes to the project or its repository, organized by historical branch contexts and timestamps.

## Recommended Usage

1. Fork this repository to maintain your own reusable version of the structural specification (optional).
2. In each project that needs a Project Atlas, add this repository or your fork as a Git submodule to keep it linked to a shared version. For a standalone copy, include `index.md` and the [SVG diagrams](assets/svg/) together, preserving the `assets/svg/` path relative to `index.md`.
3. Tell your AI agents where to find `index.md` so they can read how the Project Atlas is organized and maintained.
4. Create `project-atlas/CUSTOMIZE.md` to define customizations and exceptions for that project (optional).
5. Set up the Project Atlas based on the project's stage.
   - **Existing project.** Ask your AI agent to analyze the project and populate the Atlas with what is already in place. Include any planned changes you already know about where relevant, and identify them as planned.
   - **New project.** Before development begins, create the initial directory structure manually or ask your AI agent to generate it so the Atlas is ready for future work.
6. Have fun and build cool things! 😎

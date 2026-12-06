# Project Atlas

A reusable template for building a living atlas of software projects, mapping their design, functionality, and development journey for both humans and AI agents.

## Structure

- `project-atlas/development-plan/` — Chronologically ordered development phases and subphases.
- `project-atlas/application-design/overview/` — What the application offers.
- `project-atlas/application-design/ui/` — What the user experiences.
- `project-atlas/application-design/internals/` — How the system operates.
- `project-atlas/recent-history/` — What has recently been done, organized by historical branch contexts and timestamps.

## Usage

Use this repository as a starting point for a project's documentation. Consult the [Project Atlas structural specification](project-atlas-structure.md) for naming conventions, organization, descriptive perspectives, and navigation guidance.

If you intend to maintain a customized, reusable version of this template, I recommend forking this repository. This allows you to maintain your own adaptations while retaining a connection to the upstream repository.

The template ignores project-specific documentation by default while preserving the base directory structure. Adjust the ignore rules in downstream projects if their documentation should be version-controlled.

# Project Atlas specification

## Editing the specification

Read [`index.md`](index.md) in full before editing the Project Atlas specification. Use the existing section hierarchy and Markdown conventions to place and format changes.

Write the body of the specification in impersonal, AI-agnostic language. Use declarative statements that describe the relevant component, behavior, or rule. For example, write “Phase entries use two-digit sequential prefixes.”

When a rule or procedure applies specifically to AI agents, refer to them in the third person and link to the relevant instructions. For example, write “AI agents should follow the procedure in [Recording completed requests](index.md#recording-completed-requests) when adding or amending log entries.”

Write instructions for AI agents as direct imperatives. For example, write “Prefix phase entries with two-digit sequential numbers.” Keep the two styles separate by placing all instructions addressed to AI agents within [Instructions for AI agents](index.md#instructions-for-ai-agents).

Prefer editing the Project Atlas specification in the Project Atlas repository or a clone of it (even as a submodule). When Project Atlas serves as another project's documentation framework, use [`CUSTOMIZE.md`](index.md#project-specific-customizations-and-exceptions) for that project's changes to the Atlas itself.

## SVG diagrams

Sort sibling names lexicographically at every level in `assets/svg/`, independently of the order in which the specification explains them. Compare file and directory names together, case-sensitively, excluding trailing slashes and optional labels. Keep each subtree with its parent.

Keep the visible rows, branch connectors, SVG titles and descriptions, and Markdown alternative text consistent with the sorted hierarchy.

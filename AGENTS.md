# Project Atlas specification

## Editing the specification

Read [`index.md`](index.md) in full before editing the Project Atlas specification. Use the existing section hierarchy and Markdown conventions to place and format changes.

Write the body of the specification in impersonal, AI-agnostic language. Use declarative statements that describe the relevant component, behavior, or rule. For example, write “Phase entries use two-digit sequential prefixes.”

When a rule or procedure applies specifically to AI agents, refer to them in the third person and link to the relevant instructions. For example, write “AI agents should follow the procedure in [Recording completed requests](index.md#recording-completed-requests) when adding or amending log entries.”

Write instructions for AI agents as direct imperatives. For example, write “Prefix phase entries with two-digit sequential numbers.” Keep the two styles separate by placing all instructions addressed to AI agents within [Instructions for AI agents](index.md#instructions-for-ai-agents).

Prefer editing the Project Atlas specification in the Project Atlas repository or a clone of it (even as a submodule). When Project Atlas serves as another project's documentation framework, use [`CUSTOMIZE.md`](index.md#project-specific-customizations-and-exceptions) for that project's specific changes to the Atlas itself.

When referring to a directory in the Atlas structure, use its literal name or relative path in inline code with a trailing slash, such as `ui/` or `application-design/internals/`. Keep section titles for references to the specification itself.

In the specification and its diagrams, use the term “navigation” only in the primary heading `## Navigation guide`. Elsewhere, use “lookup” for finding information in the Atlas and context-specific terms for application behavior, such as “screen flow” or “paths through the interface”. Apply this rule to headings, prose, examples, and diagram labels.

## Markdown lists

In the specification and README, always start the description of a titled bullet on the line below its title. Use an explicit `<br>` after the title, including in lists inside table cells. Keep the title and description in the same list item.

## SVG diagrams

In `assets/svg/`, display directories before files at every hierarchy level. Sort each group lexicographically, ignoring case, independently of the specification's presentation order. Exclude trailing slashes and optional labels from comparisons. Keep each subtree with its parent.

Keep the visible rows, branch connectors, SVG titles and descriptions, and Markdown alternative text consistent with the sorted hierarchy.

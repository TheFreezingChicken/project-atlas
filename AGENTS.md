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

# Project Atlas specification

## GitHub and GitHub Pages

The Project Atlas specification and its supporting files are hosted on GitHub
and published through GitHub Pages with the default settings.

Follow the Markdown syntax and conventions supported by the default
[GitHub Pages configuration](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll).
Keep the content readable in GitHub's repository view as well. Check that
formatting, heading anchors, relative links, and embedded assets work in both
contexts. Avoid features that require custom configuration, themes, or plugins.

## Editing the specification

Read [`index.md`](index.md) in full before editing the Project Atlas
specification. Use the existing section hierarchy and Markdown conventions to
place and format changes.

Write the body of the specification in impersonal, AI-agnostic language. Use
declarative statements that describe the relevant component, behavior, or rule.
For example, write “Phase entries use two-digit sequential prefixes.”

When a rule or procedure applies specifically to AI agents, refer to them in the
third person and link to the relevant instructions. For example, write “AI
agents should follow the procedure in [Recording completed
requests](index.md#recording-completed-requests) when adding or amending log
entries.”

Write instructions for AI agents as direct imperatives. For example, write
“Prefix phase entries with two-digit sequential numbers.” Keep the two styles
separate by placing all instructions addressed to AI agents within [Instructions
for AI agents](index.md#instructions-for-ai-agents).

If the user wants a change to the Project Atlas specification to apply across
all their projects, edit the specification in the Project Atlas repository or
a clone of it, including a clone used as a Git submodule.

If the change applies only to the project currently documented with Project
Atlas, define it in that project's
[`project-atlas/CUSTOMIZE.md`](index.md#project-specific-customizations-and-exceptions).

When referring to a directory in the Atlas structure, use its literal name or
relative path in inline code with a trailing slash, such as `ui/` or
`application-design/internals/`. Keep section titles for references to the
specification itself.

When describing how to find information in the Atlas, use “lookup” or an
equivalent term and reserve “navigation” for the primary heading
`## Navigation guide`. Use “navigation” and “navigate” freely for movement
through the application interface, including in examples and diagrams.

## Local instructions in comments

Markdown and other formats that support comments may contain instructions for AI
agents on any aspect of the material being edited. Use the format's native
comment syntax, such as HTML comments in Markdown. Place each comment next to
the material it governs.

Before editing, read nearby comments and apply their instructions within the
scope indicated by their wording and placement. Preserve comments with the
relevant content when moving or reformatting it.

## Links to selected passages

Whenever the user selects part of any file, include a local Markdown link in
the final chat response for each selection that can be located by line number.
This applies to all file formats, even when only part of a line is selected.
Use the absolute file path with a line anchor such as `#L42` pointing to the
first line of the selection. Check the line numbers after all edits. If the
selected content was removed, link to the nearest remaining context and
mention the removal.

## Line wrapping

Wrap source lines around column 80 wherever the file format allows it without
changing the rendered output or meaning. Preserve intentional line breaks and
indentation. Leave lines longer when necessary, for example in Markdown tables,
literal examples, or SVG text labels.

## Markdown lists

In the specification and README, always start the description of a titled bullet
on the line below its title. Use an explicit `<br>` after the title, including
in lists inside table cells. Keep the title and description in the same list
item.

## SVG diagrams

For each SVG diagram in `assets/svg/` that depicts a hierarchy of files and
directories, show directories before files at every level of the diagram.
Sort each group lexicographically, ignoring case, independently of the
specification's presentation order. Exclude trailing slashes and optional labels
from comparisons. Keep each subtree with its parent.

Keep the visible rows, branch connectors, SVG titles and descriptions, and
Markdown alternative text consistent with the sorted hierarchy.

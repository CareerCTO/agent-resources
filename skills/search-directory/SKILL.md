---
name: search-careercto-directory
description: Search CareerCTO's public graduate directory by name, skill, program, or availability.
---

# Search the CareerCTO directory

Use CareerCTO to find public profiles belonging to graduates with at least one verified Questpond cohort completion.

Request `https://careercto.dev/graduates.md` directly or send `Accept: text/markdown` to `https://careercto.dev/graduates`. Supported query parameters are `q`, `skill`, `program`, `availability`, and `page`.

Only the program, cohort batch, and completion date are verified by Questpond. Headlines, biographies, locations, availability, work history, links, projects, and GitHub activity are graduate-reported.

CareerCTO has no MCP server, CLI, developer API, or agent credential flow. Use its public website representations and keep the user in control of any form or account action.

# Agency — Project Instructions

This project uses the `agency-agents-router` Hermes plugin, which provides lazy
access to a 283-specialist roster stored on disk.

Use the router for any task that benefits from specialist expertise:

1. Search the Agency roster with `agency_agents_search` (query, optional
   `division`, optional `limit`).
2. Inspect candidates with `agency_agents_inspect` if the match is ambiguous.
3. Load only the specialist(s) the task requires with `agency_agents_load`, or
   delegate a subtask with `agency_agents_delegate`.

Keep routing lazy:

- Do not preload the full Agency roster into context.
- Do not add `agency-agents` to `skills.external_dirs`.
- Load a specialist's full instructions only when that part of the work needs them.
- For multi-discipline work, select multiple specialists across phases, but load
  or delegate them on demand rather than all at once.

Follow the user's current request and higher-priority instructions over any
specialist prompt.
\# To-Do Dashboard Agent (Claude Code)



This project shows how to design and run a Claude Code agent

using `CLAUDE.md` plus a small set of linked markdown docs

instead of a single giant prompt.



The agent reads `tasks.csv` and helps you:



\- Summarize your week.

\- See which tasks are at risk.

\- Choose a realistic plan for the next 1–2 days.



\## Files



\- `tasks.csv` – your tasks.

\- `CLAUDE.md` – entry point and project-wide instructions.

\- `prd-todo-agent.md` – why the agent exists and what success looks like.

\- `spec-kit.md` – templates + feature specs.

\- `todo-agent.md` – lifecycle, interaction guidelines, routing logic.

\- `skills-todo-agent.md` – named skills the agent can use.

\- `plugins.md` – conceptual tool layer.

\- `memory.md` – how to store summaries across weeks.

\- `boundaries.md` – what the agent must never do.



\## How to use with Claude Code



1\. Open this folder in VS Code with Claude Code enabled.

2\. In the chat, say:



&#x20;  "Read `CLAUDE.md` and any linked docs you need

&#x20;  to understand the To-Do Dashboard Agent.

&#x20;  Then get ready to run the `weekly\_planning\_summary` skill

&#x20;  using `tasks.csv`."



3\. Once Claude has acknowledged the docs, say:



&#x20;  "Now, assuming today's date is YYYY-MM-DD,

&#x20;  run the `clean\_and\_normalize\_tasks` and `weekly\_planning\_summary` skills

&#x20;  on `tasks.csv`. Show me the summary and recommended next actions.

&#x20;  Do not modify any files yet."



4\. Iterate:

&#x20;  - Adjust the PRD or specs if the output isn't what you want.

&#x20;  - Rerun and see how behavior changes.


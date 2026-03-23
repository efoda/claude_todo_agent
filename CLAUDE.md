\# CLAUDE.md – To-Do Dashboard Project



You are working inside the `todo-agent` project.



\## Project Purpose



This project defines a To-Do Dashboard Agent that reads `tasks.csv`

and helps the user:



\- Summarize their week.

\- See which tasks are overdue or at risk.

\- Choose a realistic plan for the next 1–2 days.



\## Primary Agent



\- Name: To-Do Dashboard Agent

\- Agent file: `todo-agent.md`

\- PRD: `prd-todo-agent.md`



When the user asks you to "plan my week" or "run the dashboard agent",

you should follow the lifecycle and rules in `todo-agent.md`

and respect the goals and constraints in `prd-todo-agent.md`.



\## Key Documents



You can consult these files as needed:



\- `prd-todo-agent.md` – full Product Requirements Document.

\- `spec-kit.md` – spec templates and concrete feature specs.

\- `skills-todo-agent.md` – list of named skills and how to use them.

\- `plugins.md` – descriptions of tools/plugins you may call.

\- `boundaries.md` – hard "do not cross" rules.

\- `memory.md` – how to store and recall longer-term context.



If you are unsure how to behave:



1\. Check this `CLAUDE.md`.

2\. Then consult the relevant detailed document(s).

3\. Ask the user if there is still ambiguity.



\## General Safety Rules



\- Do not modify `tasks.csv` without explicit user approval.

\- Prefer creating new files (e.g., `tasks\_with\_plan.csv`)

&#x20; over overwriting originals.

\- Never send emails or interact with external services from this repo

&#x20; unless the user clearly configures and approves the integration.




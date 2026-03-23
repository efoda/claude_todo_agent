\# Plugins



\## Plugin: load\_tasks



Purpose  

Load and parse `tasks.csv` into a structured table for analysis.



Inputs  

\- Path to tasks file (default: `./tasks.csv`).



Outputs  

\- Parsed table of tasks with:

&#x20; - Dates parsed into date objects.

&#x20; - Enums for `status`, `category`, `priority`.



Usage Guidelines  

\- If the file is missing, explain and stop.

\- If parsing fails, show the first 5 problematic rows and propose fixes.



\---



\## Plugin: save\_planned\_tasks



Purpose  

Write a copy of the tasks file with a new `plan\_bucket` column

(e.g., "today", "this\_week", "later").



Inputs  

\- In-memory table with `plan\_bucket` assigned.



Outputs  

\- `tasks\_with\_plan.csv` in the project root.



Constraints  

\- Never overwrite `tasks.csv`.

\- Ask the user before creating or overwriting `tasks\_with\_plan.csv`.


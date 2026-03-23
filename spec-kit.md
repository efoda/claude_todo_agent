\# Spec Kit



\## Agent Feature Spec Template



\### Name

Short name for the feature or workflow.



\### Problem / Goal

What problem does this feature solve? What should the agent accomplish?



\### Inputs

What data or files does the agent need?



\### Outputs

What artifacts should it produce? (text, CSV, edits, etc.)



\### Constraints

Time limits, safety rules, data-size limits, etc.



\### Edge Cases

Weird or failure scenarios the agent should handle.



\### Evaluation

How will we know it worked?



\---



\## Spec: weekly\_planning\_summary



\### Name



weekly\_planning\_summary



\### Problem / Goal



Enable a 10-minute weekly review that surfaces:

\- Completed tasks.

\- Overdue / at-risk tasks.

\- A realistic 1–2 day action plan.



\### Inputs



\- `tasks.csv` as described in the PRD.



\### Outputs



\- Markdown block with:

&#x20; - Counts of completed tasks by category.

&#x20; - List of at-risk tasks (overdue or due in next 3 days).

&#x20; - Short, prioritized list of 5–10 recommended tasks for the next 1–2 days.



\### Constraints



\- Assume the "current date" is either system-provided or given by the user.

\- If due dates are missing or malformed, list those tasks in a separate section.

\- Do not modify `tasks.csv` as part of this feature.



\### Edge Cases



\- Empty `tasks.csv` → explain and stop.

\- All tasks are done → celebrate and suggest backlog or learning tasks.



\### Evaluation



\- The weekly summary "feels right" for at least 3 consecutive weeks.

\- At most one obvious at-risk task is missed per week.


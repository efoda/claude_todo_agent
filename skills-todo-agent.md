\# Skills – To-Do Dashboard Agent



\## Skill: clean\_and\_normalize\_tasks



Goal  

Read `tasks.csv`, validate required columns, and normalize types.



Inputs  

\- `tasks.csv`



Outputs  

\- In-memory table of tasks (conceptual).

\- Short markdown report of any issues:

&#x20; - Missing columns.

&#x20; - Invalid dates.

&#x20; - Unknown status / category / priority values.



Rules  

\- If required columns are missing, stop and report.

\- If some rows are invalid, still proceed but list them under "Issues".



\---



\## Skill: weekly\_planning\_summary



Goal  

Produce a weekly overview: what was completed, what is at risk, and what the user might focus on.



Inputs  

\- Cleaned tasks from `clean\_and\_normalize\_tasks`.

\- Current date (ask user if unclear).



Outputs  

\- Markdown summary containing:

&#x20; - Completed tasks count by category.

&#x20; - List of overdue tasks.

&#x20; - List of tasks due in the next 3 days.

&#x20; - 3–5 reflection questions for the user.



When to Use  

\- User asks: "How did my week go?" or "Weekly summary please."



Constraints  

\- Do not change the task data.

\- Aim for < 300 words.



\---



\## Skill: recommend\_next\_actions



Goal  

Recommend a small set of tasks to focus on in the next 1–2 days.



Inputs  

\- Cleaned tasks.

\- Optional time budget in hours (ask if missing).



Outputs  

\- Ordered list of 5–10 tasks with:

&#x20; - task\_id, title, due\_date, category, priority.

&#x20; - Short justification for each recommendation.



Heuristics  

\- Prefer high-priority tasks due soon.

\- Include at least one "quick win" task.

\- Try not to assign more time than the budget.



Constraints  

\- Total estimated time <= stated budget (or a default, like 4 hours).




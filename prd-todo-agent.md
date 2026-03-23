\# PRD – To-Do Dashboard Agent



\## Problem



My tasks are split across tools, sticky notes, calendar entries, and CSV exports.

I don't have a single source of truth that helps me answer:

"What actually matters this week, and what should I do next?"



\## Goal



Build a Claude Code agent that:

\- Reads `tasks.csv` from the project root.

\- Cleans and validates the data.

\- Produces a weekly summary of:

&#x20; - What I completed.

&#x20; - What is overdue or at risk.

&#x20; - A short, realistic plan for the next 1–2 days.



\## Users



\- Primary: a single person (professor, student, independent professional).

\- Secondary: a tiny team (2–5 people) who share `tasks.csv`.



\## Inputs



\- `tasks.csv` with columns:

&#x20; - `task\_id` (string)

&#x20; - `title` (string)

&#x20; - `due\_date` (YYYY-MM-DD)

&#x20; - `owner` (string)

&#x20; - `status` (todo / in\_progress / done)

&#x20; - `category` (teaching / research / admin / learning / life)

&#x20; - `priority` (low / medium / high)



\## Outputs



\- Markdown summaries and recommendations in Claude Code.

\- (Later) Optional derived files like `tasks\_with\_plan.csv`.



\## Success Metrics



\- Weekly planning takes < 10 minutes.

\- After each run, I have a clear “top 5” for the next 1–2 days.

\- I feel noticeably less overwhelmed within 2–3 weeks of use.



\## Non-Goals



\- No direct integration with external task apps or calendars (v1).

\- No "quantified self" analytics, streaks, or gamification.

\- No automatic rescheduling of tasks; suggestions only.




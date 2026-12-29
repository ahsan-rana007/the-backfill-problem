# The Backfill Problem: When Rerunning History Changes the Answer

You rerun last month's pipeline to fix a bug. The job succeeds. But the numbers come out different from what they were — not because of your fix, but because the source data itself changed underneath you.

This project is about backfills: what happens when rerunning history does not reproduce history.

## What this project explores

- How source-data revisions — late updates, corrections, deletions — silently change rerun results
- Why "just rerun it" is not a safe recovery strategy when inputs are not versioned
- Snapshot and audit patterns that make a rerun explainable: what data went in, when, and what changed since
- Why this matters even more for AI: training data that cannot be reproduced means a model that cannot be explained, compared, or safely retrained
- A beginner-friendly way to think about reproducibility before it becomes an incident

## The core question

If you reran your pipeline for last month today, would you get last month's answer — and if not, could you prove why?

## Status

This work has been submitted as a talk proposal to 2027 data-engineering and AI conferences and is awaiting decisions. Examples, patterns, and demo material will be added here as they are prepared.

## Author

Muhammad Ahsan Tariq — Paris-based MBA student at IPLME with a BSc in Computer Science, moving from Unity game development into data engineering and AI/ML. Skills include Python, SQL, PostgreSQL, Spark, ETL, Docker, and GCP.

- GitHub: https://github.com/ahsan-rana007
- Portfolio: https://ahsan-rana007.github.io/Portfolio/

## License

MIT — see [LICENSE](LICENSE).

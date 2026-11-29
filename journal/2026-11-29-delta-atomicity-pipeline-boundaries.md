# Journal - 2026-11-29 - Delta Atomicity and Pipeline Boundaries

Use this version only if you want more structure. The basic `entry.md` is enough for most days.

## Today in one sentence
- I learned that an atomic Delta table commit does not automatically make an entire multi-task, multi-table pipeline one all-or-nothing transaction.

## What I learned
- The latest verified practice log asks me to explain one Databricks Delta Lake concept in two or three sentences. Its answer section is still empty, so I am treating the prompt as a learning reflection instead of claiming that I ran a new Databricks experiment.
- My short answer would be: **Delta Lake records a successful table write as one atomic commit, so readers see either the table version before the commit or the version after it, not a half-published version. However, that guarantee belongs to the table transaction; it does not by itself roll several job tasks and several target tables into one pipeline-wide transaction.**
- The distinction matters in the NYC Mobility job graph. Bronze ingestion feeds separate Silver transformations, quality tasks run at different points, Gold marts are built later, and three analytics tasks run after Gold quality. If `green_taxi_silver` commits successfully and a later weather or Gold task fails, the earlier Delta commit does not disappear merely because the overall job is unsuccessful.
- This means **atomic** is not the same as **complete**. Atomicity protects a commit from being partially visible. Pipeline completeness asks whether every required task, table, validation, and downstream output for the run reached its expected state.
- I can think about the workflow at three levels:
  1. **Table transaction:** one Delta operation either commits a new table version or does not.
  2. **Task result:** a notebook or Python task may read several inputs, write one or more outputs, and then pass or fail.
  3. **Pipeline run:** the orchestrator evaluates dependencies and records whether the full graph succeeded.
- A green table commit is therefore evidence about one transaction, not automatic proof that the whole business workflow finished. The inverse is also important: a failed pipeline run does not prove that no data changed. Some upstream tasks may already have committed valid output before the failure occurred.
- Quality gates reduce this ambiguity when they are placed deliberately. A Silver quality task can stop Gold from consuming invalid Silver output. A Gold quality task can prevent analytics tasks from running. The gate protects downstream work, but it still does not undo an already committed upstream table version.
- Recovery should begin by locating the boundary of verified success: identify the failed task, inspect which upstream tasks completed, check the affected Delta table histories, and compare the run identifier or processing key carried by their rows. Only then can I decide whether a rerun is safe.
- **Idempotency** is what makes recovery practical. If the same logical batch can be rerun without duplicating rows or changing stable results, I do not need a fragile manual rollback for every task failure. A deterministic business key, a stable processing key, and a carefully defined `MERGE` condition can help make that rerun safe.
- I should also avoid treating every rerun as harmless. If a transformation depends on the current clock, an unpinned source snapshot, a generated identifier, or a non-deterministic rule, the second attempt may not recreate the first attempt's intended output. An idempotency claim needs evidence for those inputs and keys.
- A useful run contract would record the expected source revision, target tables, processing key, row counts, and quality results. That metadata makes a partial run observable and helps distinguish “the task failed before writing” from “the write committed but a later check failed.”

## Terms I am still learning
- **Atomic commit** - a table change becomes visible as one complete version or not at all.
- **Transaction boundary** - the exact set of changes covered by one commit guarantee.
- **Partial pipeline success** - some tasks complete and persist output before another required task fails.
- **Idempotent rerun** - repeating the same logical batch produces the same intended state without duplicates.
- **Compensating action** - a deliberate follow-up operation that corrects or reverses an earlier committed change when a wider workflow cannot be rolled back as one unit.

## What confused me
- A workflow can display one final failed status even though several earlier Delta writes are valid and committed. I still need to train myself to ask “what committed?” instead of assuming “failed run” means “no state changed.”
- I also need to verify the exact transaction scope used by each project task. A diagram shows dependencies, but it does not show whether a task writes one table, several tables, or records a shared run key across them.
- My open design question is whether a failed post-write quality check should leave the new table version in place but marked unusable, or trigger a controlled compensating action. The safer choice depends on downstream access, lineage, and whether the previous version remains valid.

## One small next step
- [ ] Choose one NYC Mobility task and document its transaction boundary: inputs read, table or tables written, processing key, post-write checks, and the safest rerun condition.

## Git checkpoint
- [ ] I created or updated a file
- [ ] I wrote a commit
- [ ] I pushed my changes

## Decisions or assumptions (optional)
- I am using the job graph to reason about task dependencies, not as proof of a November 29 execution.
- I am assuming only the general Delta guarantee that an individual table commit is atomic; I am not assuming that the entire displayed workflow shares one transaction.
- I chose recovery and idempotency as the practical consequence because this project already separates ingestion, Silver transformations, quality gates, Gold marts, and analytics tasks.

## Evidence from today (optional)
- [Daily practice-log commit `6492ab3`](https://github.com/ItsYangCoder/ItsYangCoder/commit/6492ab37d8debfb086d0b6d3e4a31fe773847601) records the Delta Lake prompt and shows that its answer section remains blank.
- [NYC Mobility job-graph asset](https://github.com/ItsYangCoder/ftw-b12-journal/blob/main/assets/2026-09-25-file-job-quality-gates.png) shows separate Bronze, Silver, quality, Gold, and analytics tasks with explicit dependencies.

## Reflection (optional)
- The most useful correction for me is that “atomic” describes a boundary, not the whole pipeline by default. I need to name that boundary every time I use the word.
- I do not have evidence that a new Delta command was executed today. What I do have is a verified practice prompt and an existing project graph that makes the concept concrete without inventing a result.
- I want to understand how the project records one processing key across task boundaries, because that would make partial-run diagnosis and safe reruns much easier to explain.

## Mood or meme (optional)
- “One atomic table commit is a strong guarantee—but it is not a magic undo button for the whole DAG.” 🧱
- ![NYC Mobility Databricks job graph with Bronze, Silver, quality, Gold, and analytics tasks](../assets/2026-09-25-file-job-quality-gates.png)
- The inspected image is safe to reuse and shows why table-level correctness and pipeline-level completion must be checked separately.

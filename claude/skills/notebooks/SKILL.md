---
name: notebooks
description: Use when creating, editing, reviewing or running a Jupyter or marimo notebook for data analysis or research; before a long or multi-notebook run or a re-run after an upstream change ("run the pipeline", "re-run from notebook 3", "refresh the notebooks"); when asked whether a notebook is ready to share or shown its results; or when a notebook cell or run is slow or runs out of memory on a large dataframe or parquet dataset.
---

# Notebooks

A research notebook displays an analysis. A reader follows it top to bottom as named steps and trusts that every output came from the code it shows, run in order, on all the data or on the sample its opening cell names.

Prose follows `write-plainly`, checked with its `check-prose.sh`, and figures follow `visualization`. In marimo, an edit re-runs a cell's dependents (or marks them stale in lazy mode), a cell shows its last expression, a plot cell ends with the figure rather than `plt.show()`, and the `.py` file saves no outputs; the IPython, `pl.Config` and batch-runner rules below do not apply.

## Never shrink the data or the analysis to make a cell finish

Never add `.sample()`, `.head()`, `[:N]` or any other row reduction to get past an out-of-memory error or a slow cell, since results computed on a subset read as full-data results. Never drop an estimator, arm, outcome window or section to save time, or run a simulation below the scale its question is about. Fix the cause or ask first, note an approved reduction beside it, and check for reductions that earlier edits inserted. Fine without asking: a display preview, a smoke run on a small slice whose numbers are never reported, pulling more data, and only as many simulation replications as the question needs.

When the project's plan records an agreed sampling strategy (fewer days, a random sample of units, a downsampled majority class), use it, and state it in the opening cell's data line and beside every result it touches. Without one, use all the data; an A/B experiment's readout is all but never sampled.

## Structure

- Open with a short cell, a line or a few bullets rendered from the config or data, stating the question, the data (source, population, time window, sampling, pull date), the result's status (final, interim, simulated, at what scale) and where the main results are; estimator and pooling detail go to the appendix.
- Before the first result, define each method, model or arm compared in one sentence, in a short list for a reader who knows the field, naming standard methods without explaining them. Call each by one name everywhere (prose, table rows, labels, legends), the field's standard term where it exists and otherwise what the thing is, replacing any code coined during the work rather than prefixing it.
- Keep one population, unit, outcome window and estimator throughout; a section that changes one says so first.
- Keep each cell to a few named steps, not one `run_everything(...)` call that hides them. Move substantial logic (more than about 20 lines of transforms, estimation or plotting) into an importable module, or a helpers cell when it is display-only and one-off. Fix a library you own rather than work around it in a cell.
- Search the notebook before adding a cell: work that varies something already there (another estimator, a wider sweep) extends that section, and other new work goes where it belongs in the argument (main result, then support, then detail), not at the end. Replace what a change supersedes, drop debugging outputs once their bug is fixed, and rebuild from an outline when patches pile up.
- A notebook that replaces or summarizes earlier ones carries every analysis of theirs the question needs: read them all, reuse their code, and list what you leave out.
- Write new code in Polars, keeping pandas only where the code already uses it; seed every random step, use repo-relative paths, and import column names, thresholds and paths from the project's config module.
- Assert the facts a frame must satisfy (unique keys, row counts kept across a join, no nulls in a key, covariates dated before treatment) in the cell that builds it.

## Outputs

- Follow every figure and table with one or two plain sentences on what it shows and means for the question, quoting only the numbers the claim needs; when an output changes, fix any of its markdown that no longer holds.
- A notebook a reader opens to get the picture fast, such as a progress check-in, is its figures with one to three bullets under each; tables, robustness variants and method notes go to the appendix.
- Give each effect, and each difference between arms, as an estimate with its interval in the reader's units, on the figure or table, never a pass or fail verdict; prose quotes only the intervals a decision turns on. Claim no or negligible effect only from a narrow interval around zero, and say it is narrow. Call a winner only when the interval on the difference excludes zero; otherwise show the ranks with their intervals, mention the leader only as a tentative best guess outside the headline, and say what would settle it.
- Never type a result, or the window, pull date, estimator or model behind one, into markdown or a figure title: render it from the config, data and result objects (`display(Markdown(f"lift {res.lift:.1%}, 95% CI [{res.lo:.1%}, {res.hi:.1%}]"))`, or `mo.md(f"...")`), and tables as DataFrames. Assert any claim the prose depends on, such as a sign or an ordering, in the cell that computes it.
- Open each section with the figure for its core comparison, then breakdowns (per segment, per fold); ablations and diagnostics go in an appendix. Say how a pooled result is weighted.
- `display()` every frame: only a cell's last bare expression renders, and IPython's output cache keeps that object alive after `del`. Show each matplotlib figure once, with `plt.show()`.
- Preview a few rows of the columns you need. In a notebook a person reads, show each finding as a figure in the main body and its full table in the appendix (every candidate, neutral and negative results included), raising the row limit (`pl.Config.set_tbl_rows`) instead of filtering.
- Round each metric to the precision it needs (a global three decimals shows 0.0004 as 0.000), cast integer-valued floats to integers, and name columns by the quantity's standard name with units, not by coined labels or abbreviations the reader's field doesn't use.
- Keep the saved file small: cap figure sizes that scale with the data, and put per-iteration logs behind a verbosity flag.

## Running

- After editing a cell, re-run it and every cell that depends on it, or restart and run all, before reading later outputs or calling the notebook done; after editing an imported module, reload it or restart. When the edit cannot change what any cell computes (a display change, a comment, a rename made everywhere) and its dependents are expensive, leave their outputs and say so.
- Leave a finished notebook as it is when upstream code changes, unless the change could move a conclusion; practically identical results count as identical.
- Run a long job you may still adjust in a live kernel you can address, so a late-cell fix re-runs against in-memory state, and a run you will not touch in a fresh-kernel batch runner (papermill, nbclient); a run whose expensive cells have not finished is cheap to restart.
- Before a long run of changed code, smoke-run the changed cells on a small slice or review them.
- Never edit a notebook while a run that saves it is in flight; the run writes back the copy it loaded. A tool's timeout on a live kernel does not stop the cell; check it before running it again.
- Run a pipeline of notebooks in its documented order (ask which ones if not told), each in a fresh kernel you stop before starting the next, and check that each output exists, has a plausible row count and came from this run.
- Before a big run, list kernels left holding memory and check whose they are before killing any. Confirm a suspected out-of-memory kill in the kernel log (`journalctl -k` or `dmesg`), since a tool can report a dead kernel as alive.

## Large data and slow cells

An out-of-memory error means the code materializes something the answer does not need, and a step on one core of many, or a run far past its estimate, is a defect: fix the plan or profile the step rather than ask for a bigger machine or wait. Before fixing a large or slow cell, running fits in parallel, setting thread counts or sizing a run on a shared machine, read `~/.claude/skills/notebooks/large-data.md`.

## Reviewing a notebook

Review before an expensive run and before sharing: read every cell, code and markdown, against the rules above and the checklist in `~/.claude/skills/notebooks/review.md`. Report each finding as cell, problem, fix, and when the fix must land: before the run (it changes what is computed or the code's structure) or before sharing (markdown and display only). When asked only to review, report; when asked to run, land every before-run fix first.

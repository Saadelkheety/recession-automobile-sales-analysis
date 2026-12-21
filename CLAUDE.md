# CLAUDE.md

IBM Data Visualization final project: how recessions affected XYZAutomotives' car sales. Part 1 is static charts, Part 2 is a Dash dashboard. The audience is company directors, not analysts.

[README.md](README.md) holds the task list, recession periods and data dictionary. Tick a task there when it is finished.

## Current state

Only documentation exists. There is no dataset, code, dependency file or test setup yet. When you add one, record its location and the exact commands to install, run and test here.

## Assignment constraints

- Use the library a task names: pandas for 1.1, Seaborn for 1.3, Matplotlib for 1.6, Plotly and Dash for Part 2.
- Use the chart type a task names, even if another would read better (for example, the pies in 1.7 and 1.8).
- Label charts and commits with the task number, such as `Task 1.4`.
- Task 1.2 also asks for a written insight, not only a chart.
- The brief lists Folium for Part 1, but no task needs a map. Ask before adding one.
- The brief uses both "XYZAutomotives" and "XYZAutomobiles". Use "XYZAutomotives".

## Data rules

- Select recession rows with `Recession == 1`, not by year. Periods 5 and 6 cover only part of a year.
- Check column names and `Vehicle_Type` values against the actual file before filtering; the brief's spellings may not match.
- Never edit the raw dataset. Do cleaning in code.
- State whether a figure is a sum or a mean. Recessions cover fewer months, so totals alone mislead when comparing periods.
- The data is synthetic. Do not present findings as facts about the real market, and describe correlation as correlation, not cause.

## Charts

- Give every chart a title, axis labels and units where known, plus a legend when it has several series.
- Keep recession and non-recession colours the same across all charts and the dashboard.
- Follow each chart with one or two sentences on what it means for the directors.

## Workflow

- Make changes on a separate branch or worktree, not directly on `main`.
- Before committing a notebook, restart the kernel and run every cell in order.

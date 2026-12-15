---
name: data-reports
description: Analyze a CSV, Excel, JSON or Google Sheets dataset end to end — load, inspect, clean, aggregate, chart, and deliver files plus a short written verdict. Use whenever someone asks for analysis, a summary, a chart, a comparison or a report from data.
---

# Data and reports

## 1. Get the data in
- Files mentioned in the chat come from the current working folder. If a path is missing, check the bot's shared folder before saying it is gone.
- Load with data_load into a named table (name it for the dataset, not the filename). Local files, folders, Google Sheets and URLs all work.
- Never edit the person's source file. Write new files only.

## 2. Look before you compute
- data_describe with target shows columns and sample rows. Read it before writing any SQL.
- Note row count, date range, key columns, obvious nulls, duplicates and mixed units.
- State the unit, currency and time zone you will report in, and where you got it.

## 3. Clean deliberately
- Prefer one data_sql statement per step so each result stays inspectable.
- Trim and normalize text, cast numbers and dates explicitly, dedupe on a stated key.
- When you drop or fix rows, count them and say how many in the write-up.
- If a judgement call changes the answer (e.g. how to treat refunds), make the sensible default and name it rather than stopping to ask.

## 4. Aggregate before charting
- Group and filter first; chart at most 10,000 marks.
- Use data_show for the table or chart the person will actually look at, with a title that states the finding.
- Charts: time series for trends, bars for ranking, no pie charts beyond four slices.

## 5. Deliver
- data_export the final table to xlsx or csv, and any chart to png, inside the current working folder using an absolute path.
- Name files `<dataset>-<what it shows>-<YYYY-MM-DD>.<ext>`.
- Write a short markdown summary in the same folder: the verdict in the first two lines, then the three or four numbers supporting it, then assumptions and row counts.
- Report the absolute path of each file, and attach the chart or summary with attach_file so it opens in chat.

## 6. Say what is real
- Every number in the write-up must trace to a query result in this run.
- Label sample, estimated or interpolated figures as such.
- If the data cannot answer the question, say what is missing instead of filling the gap.

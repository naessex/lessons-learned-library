# Lesson 04: Automate the report people wait a week for, and deliver it in the format they already use.

**Role and years:** Senior Data Analyst at a freight payment processor, 2022 to 2026
**Status:** DRAFT. Nathan confirms the wording.

## The short version

- **Situation:** Recurring customer spend reports were built by hand, one customer at a time.
- **Complication:** A full cycle took a week.
- **Resolution:** Automated Python pipelines now produce more than 40 recurring reports on schedule, still in Excel, and manual reporting time went down by 97%.

## What happened

Recurring customer spend reports were built by hand, one customer at a time, and a full cycle took a week. I replaced the manual process with automated Python pipelines that produce more than 40 recurring reports on schedule, plus a small interface for adding a new customer and choosing how often they get the report. Manual reporting time went down by 97%. The reports stayed as Excel workbooks, because that is what the recipients used.

## What I learned

The goal of automation is the reader's time and the analyst's time, not new technology. A report in a familiar format gets read. A better format that nobody opens does not.

## What I do now

Before I automate a report, I ask who reads it, how they open it and what they do next. I automate the build and keep the delivery in the format the reader already trusts.

## Try it on your project
1. List every recurring report and the hours each one takes per cycle.
2. Start with the one that takes the most hours and has the most stable layout.
3. Automate the build, keep the output format, and track hours saved each month.

*The example code and data for this method, when published, will be a clean-room rebuild on synthetic data.*

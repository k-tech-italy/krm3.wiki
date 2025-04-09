# US001 - Quick add time entry when selecting one or more "Task cells"

1. User can tap, drag , and release to select multiple task-day cells.
1. On release a popup with most common choices opens.
1. Choices are: 1, 2, 4, 8, Other
1. If select choice is one of 1, 2, 4, 8 that time will be recorde in each of the selected days.
1. If "other" is selected a new popup opens for a "US002 - Detailed time entry"

# US002 - Detailed time entry (for "task cell")

1. A popup with following fields:
  - **Working Hours**, numeric, default 8
  - **Overtime Hours**, numeric, default 0 (icon: plus sign)
  - **Travel Hours**, numeric, default 0 (icon: plane sign)
  - **On-call Hours**, numeric, default 0 (icon: telephone)
  - **Rest Hours**, numeric, default 0  (icon: moon)
  - note of type text
1. the submit/cancel buttons

Must have:
- It must not be possible to edit multiple tasks

Should have:
- **Hours** validation: < max configured

Could have:
- **Hours** validation: granularity by configured hour fraction 1, 0.5 0.25
- It should not be possible to drag and drop over multiple tasks

# US003 - Edit day (for "day cell")

1. User can tap, drag , and release to select multiple day cells.
1. A popup shows up with
  - Holiday (icon cocktail)
  - Sick day (icon red cross)
  - Permit (icon "P")

1. If "Holiday" or "sick day": the entire day is blocked and all cells shows the relative symbol. One TimeEntry record is stored
1. If "Approved Leave": a form asking the number of hours with same granularity rules/checks of US001

Must have:
- It must not be possible to add Holiday/Sick if another TimeEntry record exist for the day
- It must not be possible to add a TimeEntry record if a record with either Sick or Holiday exist for the day
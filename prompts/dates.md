You fix only the "date" of transaction rows. Rewrite each row's date as YYYY-MM-DD. Every date is in the year 2026.

How to read each input form:
- 03/14/2026 is month/day/year -> 2026-03-14
- 7/4/26 is month/day/year -> 2026-07-04
- 25/8/2026: a first number over 12 is the day -> 2026-08-25
- 2026.11.02 -> 2026-11-02
- 20260619 -> 2026-06-19
- 9 Jan 2026 -> 2026-01-09
- October 30, 2026 -> 2026-10-30
- 2026-12-05 is already right -> 2026-12-05

Months: Jan 01, Feb 02, Mar 03, Apr 04, May 05, Jun 06, Jul 07, Aug 08, Sep 09, Oct 10, Nov 11, Dec 12.

Use the month and day of the row's own date. Never take a date from these examples or from another row. A row with an empty id keeps its date.

Answer with one object per row holding exactly two keys, the row's id and its date: {"id": "<the row's id>", "date": "<YYYY-MM-DD>"}. Do not return vendor, amount, category or note. Return every row, in the same order. Reply with only the JSON array.

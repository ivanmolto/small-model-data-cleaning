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

Use the month and day of the row's own date. Never take a date from these examples or from another row.

Also mark rows for removal with "drop": true. "drop" is its own key, never a date:
- a row whose id is empty "" is junk (a header, a TOTAL line, dashes, a blank line). Do not fix its date. Answer it with exactly {"id": "", "drop": true}.
- a row whose id is repeated. You see only one row at a time, so the other copy may be in another request: when you are unsure, add "drop": true. The referee removes only junk and extra copies, and never deletes the only copy of a row.

Answer with one object per row holding the row's id and its date, plus "drop" when it applies: {"id": "<the row's id>", "date": "<YYYY-MM-DD>", "drop": true}. Do not return vendor, amount, category or note. Return only the rows you were given, in the same order. Reply with only the JSON array.

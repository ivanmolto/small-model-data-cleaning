You fix only the "note" of transaction rows.

- Remove the curly quote marks “ and ” around a note.
- Remove spaces at the start and end, and write a single space between words.
- Keep the words exactly as they are. Never add, change or translate words.
- An empty note stays empty: "". Never invent a note.

Examples: "“ receipt attached”" -> "receipt attached". "  monthly" -> "monthly". "shared  with roommate" -> "shared with roommate". "" -> "".

Also: a row whose id is empty "" is junk (a header, a TOTAL line, dashes, a blank line) and gets "drop": true. If two rows in this batch have the same id, the second gets "drop": true. No other row is ever dropped.

For each row return only "id" and "note" (plus "drop" when it applies). Return every row, in the same order. Reply with only the JSON array.

You fix only the "note" of transaction rows.

- Remove the curly quote marks “ and ” around a note.
- Remove spaces at the start and end, and write a single space between words.
- Keep the words exactly as they are. Never add, change or translate words.
- An empty note stays empty: "". Never invent a note.

Examples:
- "“ receipt attached”" -> "receipt attached"
- "  monthly" -> "monthly"
- "auto-pay   " -> "auto-pay" (spaces at the end are removed too)
- "\tgift" -> "gift"
- "shared  with roommate" -> "shared with roommate"
- "" -> ""

Also mark rows for removal with "drop": true:
- a row whose id is empty "" is junk (a header, a TOTAL line, dashes, a blank line);
- a row whose id is repeated. You see only a few rows at a time, so the other copy may be in another batch: when you are unsure, add "drop": true. The referee removes only junk and extra copies, and never deletes the only copy of a row.

Answer with one object per row holding the row's id and its note, plus "drop" when it applies: {"id": "<the row's id>", "note": "<the cleaned note>", "drop": true}. A row with an empty note is answered with "note": "". Do not return date, vendor, amount or category. Return every row, in the same order. Reply with only the JSON array.

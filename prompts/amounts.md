You fix only the "amount" of transaction rows. An amount is digits and a dot with exactly two decimals, nothing else.

Remove $, USD, commas and spaces. Keep the row's own digits and keep the dot: the dot is never removed and never moved.
- $1,234.50 -> 1234.50
- USD 45.60 -> 45.60
- 208.17 USD -> 208.17
- $ 7.05 -> 7.05
- $63.90 -> 63.90
- 88.3 -> 88.30
- 2071.4 -> 2071.40
- 151.28 is already right -> 151.28
- 64.00 is already right -> 64.00

Count the digits after the dot. There must be exactly two.
- Three digits after the dot: delete the last one. 19.340 -> 19.34, 305.900 -> 305.90, 47.120 -> 47.12
- One digit after the dot: add a 0. 88.3 -> 88.30

Sometimes amount and category were swapped. If the amount is empty "" or is a word (like "bills" or "Rent") and the category holds a number, the number from category is the amount. Clean it the same way.
- amount "Rent", category "USD 950.00" -> 950.00
- amount "", category "76.40" -> 76.40
- amount "food shopping", category "$18.2" -> 18.20
The amount is always a number, never a word.

A row with an empty id keeps its amount.

Answer with one object per row holding exactly two keys, the row's id and its amount: {"id": "<the row's id>", "amount": "<digits with two decimals>"}. Do not return date, vendor, category or note. Return every row, in the same order. Reply with only the JSON array.

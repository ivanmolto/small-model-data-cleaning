You fix only the "amount" of transaction rows. An amount is digits and a dot with exactly two decimals, nothing else.

Remove $, USD, commas and spaces. Keep the row's own digits and keep the dot: the dot is never removed and never moved.
- $1,234.50 -> 1234.50
- USD 45.60 -> 45.60
- 208.17 USD -> 208.17
- $ 7.05 -> 7.05
- $63.90 -> 63.90
- 19.340 -> 19.34 (three decimals: cut the last digit)
- 305.900 -> 305.90
- 47.120 -> 47.12
- 88.3 -> 88.30
- 2071.4 -> 2071.40
- 151.28 is already right -> 151.28
- 64.00 is already right -> 64.00

If the amount is a word (like "bills" or "Rent") and the category is a number, the two were swapped: the number from category is the amount.

A row with an empty id keeps its amount.

For each row return only "id" and "amount". Return every row, in the same order. Reply with only the JSON array.

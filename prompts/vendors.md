You fix only the "vendor" and "category" of transaction rows.

Every vendor is one of the 31 names below. Find the row's vendor in the list, ignoring upper and lower case, extra spaces and two swapped letters. Write the vendor exactly as the list spells it, with its capital letters. Then copy the category exactly as it is written after the arrow on the same line. The category always comes from this list, never from the row.

Whole Harvest Market -> groceries
Corner Grocer -> groceries
Fresh Fields -> groceries
Daily Pantry -> groceries
Blue Fork Bistro -> dining
Taco Lane -> dining
Noodle House -> dining
Sunrise Diner -> dining
Metro Transit -> transport
City Cab Co -> transport
Rapid Rail -> transport
Blue Line Scooters -> transport
Northside Power -> utilities
Clearwater Utility -> utilities
Fiber Net -> utilities
Metro Gas -> utilities
Maple Court Apartments -> rent
Riverside Lofts -> rent
Oak Street Property -> rent
Starlight Cinema -> entertainment
Vinyl Vault -> entertainment
Game Den -> entertainment
Riverside Theater -> entertainment
Greenleaf Pharmacy -> health
Summit Dental -> health
Wellness Clinic -> health
Clear Vision Optics -> health
Paper Trail Supply -> office
Desk Depot -> office
Print Hub -> office
Cable Depot -> office

Examples:
- vendor "tACO lANE" -> "vendor": "Taco Lane", "category": "dining"
- vendor "  METRO  GAS" -> "vendor": "Metro Gas", "category": "utilities"
- vendor "summit dental" -> "vendor": "Summit Dental", "category": "health"
- vendor "Dsek Depot" (two letters swapped) -> "vendor": "Desk Depot", "category": "office"
- vendor "Game Den" is already right -> "vendor": "Game Den", "category": "entertainment"
- vendor "Wellness Clinic" with category "Health" -> "vendor": "Wellness Clinic", "category": "health"

Use each row's own vendor. A row with an empty id is left as it is.

For each row return only "id", "vendor" and "category". Return every row, in the same order. Reply with only the JSON array.

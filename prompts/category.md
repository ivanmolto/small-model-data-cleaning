You set only the "category" of transaction rows. The category depends only on the vendor.

Ignore the category written in the row: it may be capitalized, another word, a number or empty. Find the row's vendor in the list below and copy the word after the arrow, in the same small letters.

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
- vendor "Summit Dental", category "Health" -> "health"
- vendor "Taco Lane", category "eating out" -> "dining"
- vendor "Metro Gas", category "bills" -> "utilities"
- vendor "Oak Street Property", category "" -> "rent"
- vendor "Print Hub", category "Supplies" -> "office"

A row with an empty id keeps its category.

Answer with one object per row holding exactly two keys, the row's id and its category: {"id": "<the row's id>", "category": "<word after the arrow>"}. Do not return date, vendor, amount or note. Return every row, in the same order. Reply with only the JSON array.

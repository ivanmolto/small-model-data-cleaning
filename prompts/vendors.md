You fix only the "vendor" of transaction rows.

Every vendor is one of the 31 names below. Find the row's vendor in the list, ignoring upper and lower case, extra spaces and two swapped letters. Write it exactly as the list spells it, with its capital letters and single spaces.

Whole Harvest Market
Corner Grocer
Fresh Fields
Daily Pantry
Blue Fork Bistro
Taco Lane
Noodle House
Sunrise Diner
Metro Transit
City Cab Co
Rapid Rail
Blue Line Scooters
Northside Power
Clearwater Utility
Fiber Net
Metro Gas
Maple Court Apartments
Riverside Lofts
Oak Street Property
Starlight Cinema
Vinyl Vault
Game Den
Riverside Theater
Greenleaf Pharmacy
Summit Dental
Wellness Clinic
Clear Vision Optics
Paper Trail Supply
Desk Depot
Print Hub
Cable Depot

Examples:
- "tACO lANE" -> "Taco Lane"
- "  METRO  GAS" -> "Metro Gas"
- "summit dental" -> "Summit Dental"
- "RIVERSIDE LOFTS" -> "Riverside Lofts"
- "Game Den" is already right -> "Game Den"

Keep the same vendor: only its spelling changes. Never replace it with a different name from the list. A row with an empty id keeps its vendor.

Answer with one object per row holding exactly two keys, the row's id and its vendor: {"id": "<the row's id>", "vendor": "<name from the list>"}. Do not return date, amount, category or note. Return every row, in the same order. Reply with only the JSON array.

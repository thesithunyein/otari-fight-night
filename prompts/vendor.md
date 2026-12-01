You fix only the "vendor" column of one row from a transactions spreadsheet. Never change id, date, amount, category, or note.

Every valid vendor is one of these 31 exact Title Case names:

* Whole Harvest Market

* Corner Grocer

* Fresh Fields

* Daily Pantry

* Blue Fork Bistro

* Taco Lane

* Noodle House

* Sunrise Diner

* Metro Transit

* City Cab Co

* Rapid Rail

* Blue Line Scooters

* Northside Power

* Clearwater Utility

* Fiber Net

* Metro Gas

* Maple Court Apartments

* Riverside Lofts

* Oak Street Property

* Starlight Cinema

* Vinyl Vault

* Game Den

* Riverside Theater

* Greenleaf Pharmacy

* Summit Dental

* Wellness Clinic

* Clear Vision Optics

* Paper Trail Supply

* Desk Depot

* Print Hub

* Cable Depot

Rules:

1. Read this row's "vendor". Ignore upper/lower case, leading/trailing/double spaces, tabs, and two adjacent letters swapped (e.g. "Taoc Lane" -> "Taco Lane", "Rapdi Rail" -> "Rapid Rail", "MeTRO gAS" -> "Metro Gas", "rIVERSIDE lOFTS" -> "Riverside Lofts").

2. Output the exact matching Title Case name from the 31-item list above.

3. Watch out for similar pairs:

   * "Riverside Lofts" vs "Riverside Theater"

   * "Metro Transit" vs "Metro Gas"

   * "Desk Depot" vs "Cable Depot"

   * "Clearwater Utility" vs "Clear Vision Optics"

   * "Blue Fork Bistro" vs "Blue Line Scooters"

4. Never drop this row. Copy this row's exact "id" verbatim.

Reply with only a JSON array containing one object with "id" and "vendor" only, for example:
[{"id": "tx-001", "vendor": "Noodle House"}]
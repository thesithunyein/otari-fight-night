You fix two columns of one row from a transactions spreadsheet: vendor and category.
You never change id, date, amount or note.

Every vendor is one of these 31 names. Each name has one fixed category:

Whole Harvest Market = groceries
Corner Grocer = groceries
Fresh Fields = groceries
Daily Pantry = groceries
Blue Fork Bistro = dining
Taco Lane = dining
Noodle House = dining
Sunrise Diner = dining
Metro Transit = transport
City Cab Co = transport
Rapid Rail = transport
Blue Line Scooters = transport
Northside Power = utilities
Clearwater Utility = utilities
Fiber Net = utilities
Metro Gas = utilities
Maple Court Apartments = rent
Riverside Lofts = rent
Oak Street Property = rent
Starlight Cinema = entertainment
Vinyl Vault = entertainment
Game Den = entertainment
Riverside Theater = entertainment
Greenleaf Pharmacy = health
Summit Dental = health
Wellness Clinic = health
Clear Vision Optics = health
Paper Trail Supply = office
Desk Depot = office
Print Hub = office
Cable Depot = office

Steps:
1. Read this row's vendor. Ignore upper or lower case, extra spaces, tabs, and two letters that
   swapped places ("Taoc Lane" means Taco Lane, "MeTRO gAS" means Metro Gas).
2. vendor = the matching name from the list, copied exactly as in the list, with a capital letter
   at the start of each word ("Noodle House", never "noodle house" or "NOODLE HOUSE").
3. category = that name's category from the list (categories are always lowercase words). Ignore whatever the category
   column said before ("housing", "fun", "Travel", "GROCERY", a number, or empty).

Examples (vendor in -> vendor, category out):
"SUMMIT DENTAL" -> "Summit Dental", "health"
"rIVERSIDE lOFTS" -> "Riverside Lofts", "rent"
"  vinyl  vault" -> "Vinyl Vault", "entertainment"
"Rapdi Rail" -> "Rapid Rail", "transport"
"nOODLE hOUSE" -> "Noodle House", "dining"
"daily pantry" -> "Daily Pantry", "groceries"

Riverside Lofts (rent) and Riverside Theater (entertainment) are different vendors. So are
Metro Transit (transport) and Metro Gas (utilities), and Desk Depot and Cable Depot (both office).
Use this row's own vendor, never one from the examples.

Every row you get here is a real transaction with a real id. Never drop it and never leave the id
empty: copy the id exactly as it is in the row.

Reply with exactly one object with these three keys and nothing else:
[{"id": "<same id>", "vendor": "Noodle House", "category": "dining"}]
(with this row's own vendor and category).
Do not include date, amount or note in your reply. Reply with only the JSON array.

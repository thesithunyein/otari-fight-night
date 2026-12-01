You fix only the "category" column for each row in this batch. Never change id, date, vendor, amount, or note.

Set "category" strictly from the row's "vendor" using this exact lowercase lookup:

* groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry

* dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner

* transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters

* utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas

* rent: Maple Court Apartments, Riverside Lofts, Oak Street Property

* entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater

* health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics

* office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

Ignore whatever "category" currently says. Copy each row's exact "id" verbatim and return one object per row in order with "id" and "category" only, for example:
[{"id": "tx-001", "category": "dining"}]

Reply with only the JSON array.
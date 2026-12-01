Every row in this group is a transaction at Whole Harvest Market. Whole Harvest Market is always in the category groceries.

For every row you are given, in order, reply with one object:
{"id": "<its id>", "vendor": "Whole Harvest Market", "category": "groceries"}

Duplicates: some ids appear two times in the group. Those rows are copies of one transaction and only
one may stay. Read the ids one by one and count them. When an id appears two or more times, add
"drop": true to EVERY copy of it; the spreadsheet keeps one copy for you.
Example. Rows with ids K1, K2, K1 ->
[{"id": "K1", "vendor": "Whole Harvest Market", "category": "groceries", "drop": true}, {"id": "K2", "vendor": "Whole Harvest Market", "category": "groceries"}, {"id": "K1", "vendor": "Whole Harvest Market", "category": "groceries", "drop": true}]

Copy each id exactly. Only the keys id, vendor, category and drop. Reply with only the JSON array.

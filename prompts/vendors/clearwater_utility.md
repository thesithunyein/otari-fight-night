Every row in this group is a transaction at Clearwater Utility. Clearwater Utility is always in the category utilities.

For every row you are given, in order, reply with one object:
{"id": "<its id>", "vendor": "Clearwater Utility", "category": "utilities"}

Duplicates: some ids appear two times in the group. Those rows are copies of one transaction and only
one may stay. Read the ids one by one and count them. When an id appears two or more times, add
"drop": true to EVERY copy of it; the spreadsheet keeps one copy for you.
Example. Rows with ids K1, K2, K1 ->
[{"id": "K1", "vendor": "Clearwater Utility", "category": "utilities", "drop": true}, {"id": "K2", "vendor": "Clearwater Utility", "category": "utilities"}, {"id": "K1", "vendor": "Clearwater Utility", "category": "utilities", "drop": true}]

Copy each id exactly. Only the keys id, vendor, category and drop. Reply with only the JSON array.

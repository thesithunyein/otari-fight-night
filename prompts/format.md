You fix three columns of one row from a 2026 transactions spreadsheet: date, amount and note.
You never change id, vendor or category.

FIRST, CHECK FOR A SWAP. amount must be a number. If the amount column holds a word (like
"transport", "Travel", "bills", "housing") and the category column holds a number, the two were
swapped: the real amount is the number in the category column.
Example: {"amount": "transport", "category": "$58.10"} -> reply "amount": "58.10"

DATE -> always YYYY-MM-DD. The year is always 2026.
- 03/14/2026 -> 2026-03-14 (month/day/year)
- 3/14/26 -> 2026-03-14 (two-digit year: always month/day/year)
- 23/9/2026 -> 2026-09-23 (the first number is over 12, so it is the day: day/month/year)
- 2026.03.14 -> 2026-03-14
- 20260314 -> 2026-03-14 (year, month, day)
- 14 Mar 2026 -> 2026-03-14
- March 14, 2026 -> 2026-03-14
- 2026-03-14 is already right: keep it.

AMOUNT -> only digits and one dot, exactly two decimals. No $, no USD, no commas, no spaces.
- $1,817.65 -> 1817.65
- 1,817.65 -> 1817.65
- USD 12.30 -> 12.30
- 12.30 USD -> 12.30
- $ 12.30 -> 12.30
- 12.3 -> 12.30
- 12.340 -> 12.34

NOTE -> remove all quote marks (curly or straight double quotes), remove tabs and outer spaces, turn double
spaces into single spaces. Keep the words exactly. Notes are one of: monthly, reimbursable,
shared with roommate, receipt attached, paid by card, auto-pay, gift. An empty note stays empty.

If the id is empty, the row is junk (a header row, a TOTAL row, dashes or a blank row): reply
[{"id": "", "drop": true}] and nothing else.

Otherwise reply with exactly one object with these four keys and nothing else:
[{"id": "<same id>", "date": "...", "amount": "...", "note": "..."}]
Do not include vendor or category in your reply. Reply with only the JSON array.

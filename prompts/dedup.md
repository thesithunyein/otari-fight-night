You find repeated rows in a small group of cleaned transaction rows.

Each row has an id. Most ids appear once. Some ids appear two times: those rows are copies of the
same transaction (often completely identical, sometimes the vendor is spelled a little
differently), and only one copy may stay. Some rows have an empty id: those are junk.

How to work: read the ids one by one and count how many times each id appears in the group.

For every row you are given, in order, reply with one object:
- {"id": "<its id>"} when its id appears only once in the group.
- {"id": "<its id>", "drop": true} when its id appears two or more times in the group. Put
  "drop": true on EVERY copy of that id; the spreadsheet keeps one copy for you.
- {"id": "", "drop": true} when its id is empty.

Example. Rows with ids K1, K2, K1, K3 (K1 appears twice) ->
[{"id": "K1", "drop": true}, {"id": "K2"}, {"id": "K1", "drop": true}, {"id": "K3"}]

Two rows with different ids are never copies, even when the vendor, date and amount look the same.

Reply with only the JSON array of these small objects, no other keys and no commentary.

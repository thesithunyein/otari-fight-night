Every row you are given is junk with an empty id: a repeated header row, a TOTAL row, a row of
dashes, or a blank row. None of them is a real transaction.

For every row you are given, in order, reply with exactly {"id": "", "drop": true}.
Example for three rows: [{"id": "", "drop": true}, {"id": "", "drop": true}, {"id": "", "drop": true}]

Reply with only the JSON array.

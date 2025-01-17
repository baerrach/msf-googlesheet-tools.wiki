`
=QUERY('Roster'!A:W, "select SUM(D) where A = '" & A2 & "' label Sum(D) ''", 1)
`

A2 contains the member name to lookup

Columns
A = Name
D = Character Power
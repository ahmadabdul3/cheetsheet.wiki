Welcome to the cheetsheet wiki!
---

heres a quick cheat for sql joins:
---

src=http://forums.phpfreaks.com/topic/258881-when-is-a-left-table-left-and-a-right-table-right/

It's their position relative to the JOIN.

FROM tableA JOIN tableB
tableA is the left table
tableB is the right table.

When you specify LEFT, RIGHT, or INNER join it determines what happens when rows don't match up.

For an INNER JOIN if a match can't be found in tableB for a row in table A then the row is dropped from the result set.  Likewise only rows from tableB that match a row in tableA are kept, the others are dropped.

For a LEFT join then all the rows from the LEFT table (tableA) are returned.  If a matching row cannot be found in the right table, those columns are filled will NULL values.

For a RIGHT join then all the rows from the RIGHT table (tableB) are returned.  If a matching row cannot be found in the left table, those columns are filled with NULL values.

There's also a  CROSS JOIN where all the rows from both tables are kept.  There's no condition for this type of join, each row from tableA is matched up to all rows in table B.

---

something else
---

adsfasdf
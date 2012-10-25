1,Grouping
```
select <column(s)>
from <table(s)>
where <condition>
group by <group column(s)>
[having <group condition(s)>];

Those rows retrieved by the selected clause that have the same value(s) for <group column(s)> are grouped. Aggregations specied in the select clause are then applied to each group separately.It is important that only those columns that appear in the <group column(s)> clause can be listed without an aggregate function in the select clause !Otherwise, how can sql know which row that in a group should be display!!!

Once groups have been formed, certain groups can be eliminated based on their properties,e.g., if a group contains less than three rows. This type of condition is specied using the  having clause.


A query containing a group by clause is processed in the following way:
1. Select all rows that satisfy the condition specied in the where clause.
2. From these rows form groups according to the group by clause.
3. Discard all groups that do not satisfy the condition in the having clause.
4. Apply aggregate functions to each group.
5. Retrieve values for the columns and aggregations listed in the select clause.

having clause working against every group
```
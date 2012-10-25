1,Grouping
```
select <column(s)>
from <table(s)>
where <condition>
group by <group column(s)>
[having <group condition(s)>];

Those rows retrieved by the selected clause that have the same value(s) for <group column(s)>
are grouped. Aggregations specied in the select clause are then applied to each group separately.
It is important that only those columns that appear in the <group column(s)> clause
can be listed without an aggregate function in the select clause !Otherwise, how can sql know which row that in a group should be display!!!

```
## SQL execute order
when a query is submitted to the database, it is executed in the following order:

_**1 FROM clause**_

_**2 WHERE clause**_

_**3 GROUP BY clause**_

_**4 HAVING clause**_

**_5 SELECT clause_**

_**6 ORDER BY clause**_

So why is it important to understand this?
When a query is executed,
First all the tables and their join conditions are executed filtering out invalid references between them.
Then the WHERE clause is applied which again filters the records based on the condition given.
Now you have handful of records which are GROUP-ed
And HAVING clause is applied on the result.
As soon as it is completed, the columns mentioned are selected from the corresponding tables.
And finally sorted using ORDER BY clause.
So when a query is written it should be verified based on this order, otherwise it will lead wrong resultsets.

2,Grouping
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



3, JOIN
http://zh.wikipedia.org/wiki/%E8%BF%9E%E6%8E%A5_(SQL)
http://blog.163.com/jxgyzhang@126/blog/static/368141532008624105456174/
refer http://www.codinghorror.com/blog/2007/10/a-visual-explanation-of-sql-joins.html

Suppose you have two Tables, with a single column each, and data as follows:
```
A    B
-    -
1    3
2    4
3    5
4    6


Inner join

An inner join using either of the equivalent queries gives the intersection of the two tables, i.e. the two rows they have in common.

select * from a INNER JOIN b on a.a = b.b;
select a.*,b.*  from a,b where a.a = b.b;

a | b
--+--
3 | 3
4 | 4


Left outer join

A left outer join will give all rows in A, plus any common rows in B.

select * from a LEFT OUTER JOIN b on a.a = b.b;
select a.*,b.*  from a,b where a.a = b.b(+);

a |  b  
--+-----
1 | null
2 | null
3 |    3
4 |    4
Full outer join

A full outer join will give you the union of A and B, i.e. All the rows in A and all the rows in B. If something in A doesn't have a corresponding datum in B, then the B portion is null, and vice versa.

select * from a FULL OUTER JOIN b on a.a = b.b;

 a   |  b  
-----+-----
   1 | null
   2 | null
   3 |    3
   4 |    4
null |    6
null |    5
```
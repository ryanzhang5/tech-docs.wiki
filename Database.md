## Transaction Boundary
The Connection attribute auto-commit specifies when to end transactions. Enabling
auto-commit causes the JDBC driver to do a transaction commit after each
individual SQL statement as soon as it is complete. The point at which a statement
is considered to be “complete” depends on the type of SQL statement as well as
what the application does after executing it:

a,For Insert, Update, Delete, and DDL statements, the statement is complete as soon as it has finished executing.

b,For Select statements, the statement is complete when the associated result set is closed. The result set is closed as soon as one of the following occurs:

(1)all of the rows have been retrieved 

(2)the associated Statement object is re-executed

(3)another Statement object is executed on the same connection

c,For CallableStatement objects, the statement is complete when all of the associated result sets have been closed.

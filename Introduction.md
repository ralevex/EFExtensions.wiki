## Welcome to the EFExtensions wiki!
Entity Framework is a great tool for programmatic access to relational data in the form of domain-specific objects, eliminating the need for most of the data access plumbing code that developers usually need to write. Using class model, it allows programmers to express rather complex SQL queries in the form of operations on objects, for which the framework then generates efficient SQL queries.

However, there are some deficiencies in the way framework implements UPDATE and DELETE operations, which stem from the fact that these operations involve:

* loading respective records into the context;
* updating respective records or marking them for deletion in the context;
* materializing changes implemented within the context to the underlying DB.

Details of implementing basic CRUD operations using Entity framework outlined, for example, in framework tutorial for [connected](http://www.entityframeworktutorial.net/crud-operation-in-connected-scenario-entity-framework.aspx) and [disconnected](http://www.entityframeworktutorial.net/EntityFramework4.3/update-entity-using-dbcontext.aspx) database context scenarios.

The overhead introduced by loading database records into the Entity Framework context and then materializing changes to the context, usually in the form of multiple SQL statements submitted to the engine, could be justified if the logic for updates and deletions is very specific and tied to properties of individual records. However, for update and delete scenarios involving (a) multiple records that (b) can be identified by a common criteria, the overhead of loading data into the context and then materializing changes to the context is unnecessary - it would be much more efficient to offload these operations directly to the underlying database engine in the form of UPDATE or DELETE SQL statements.

The goal of UPDATE and DELETE Entity Framework extensions, provided in this project, is to facilitate offloading of these operations to the database engine.

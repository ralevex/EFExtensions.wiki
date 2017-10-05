# Welcome to the EFExtensions wiki!

Entity Framework is a great tool for programmatic access to relational data in the form of domain-specific objects, eliminating the need for most of the data access plumbing code that developers usually need to write. Using class model it allows programmers to express rather complex SQL queries in the form of operations on objects, for which the framework generates efficient SQL queries.

However, there are some deficiencies in the way framework implements UPDATE and DELETE operations, which stem from the fact that these operations involve:
* loading respective records into the context;
* updating respective records or marking them for deletion in the context;
* materializing changes implemented within the context to the underlying DB.



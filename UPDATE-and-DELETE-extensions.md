Entity Framework allows for submitting [raw SQL statements](https://msdn.microsoft.com/en-us/library/jj592907(v=vs.113).aspx) to the underlying database engine. For UPDATE and DELETE operations this would allow to bypass the deficiencies of implementing update and delete through Entity Framework database context as we discussed earlier. However, to do this a programmer would have to leave the convenient space of domain-specific objects and delve into intricacies of SQL, relate the names of the objects and properties to the names of underlying database tables and fields, figure out how to pass parameters from the programming context to SQL statement context, etc.

Wouldn't it be nice if we could construct a query completely within the Entity Framework, and then _magically_ apply update or delete operation to the set of records identified by the query? This is exactly what **UPDATE** and **DELETE** extensions provided in this project do!

Given an instance of IQueryable interface constructed using Entity Framework, **UPDATE** and **DELETE** extensions generate respective SQL statements and submit them for execution to the underlying database engine. 

Let's look at some usage examples. These examples will be against a simple database containing **Students**, **Courses**, and **Registrations** tables defined as following:


     CREATE TABLE [dbo].[Students]  
	   (  
	   [StudentId] [uniqueidentifier] NOT NULL,
	   [FirstName] [nvarchar](16) NOT NULL,
	   [LastName] [nvarchar](32) NOT NULL,
           PRIMARY KEY CLUSTERED ([StudentId])
	   );

     CREATE TABLE [dbo].[Courses]
	   (
	   [CourseId] [uniqueidentifier] NOT NULL,
	   [CourseName] [nvarchar](32) NOT NULL,
		  PRIMARY KEY CLUSTERED ([CourseId])
	   );  

     CREATE TABLE [dbo].[Registrations]
	   (
	   [CourseId] [uniqueidentifier] NOT NULL,
	   [StudentId] [uniqueidentifier] NOT NULL,
	   [RegistrationDate] [date] NOT NULL,
		  PRIMARY KEY CLUSTERED ([CourseId], [StudentId]),
		  FOREIGN KEY([CourseId])	REFERENCES [dbo].[Courses] ([CourseId])
		  FOREIGN KEY([StudentId])	REFERENCES [dbo].[Students] ([StudentId])
	   );  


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

This database can be defined in Entity Framework as the following set of objects:

    [Table("[dbo].[Students]")]
    public class Student
        {
        [Column("StudentId", Order = 1), Key]
        public Guid StudentId { get; set; }
        [Column("FirstName"), Required, MaxLength(32)]
        public string FirstName { get; set; }
        [Column("LastName"), Required, MaxLength(64)]
        public string LastName { get; set; }
        [InverseProperty(nameof(Registration.StudentObject))]
        public virtual ICollection<Registration> RegistrationsCollection { get; set; }
        }  

    [Table("[dbo].[Courses]")]
    public class Course
        {
        [Column("CourseId", Order = 1), Key]
        public Guid CourseId { get; set; }
        [Column("CourseName"), Required, MaxLength(64)]
        public string CourseName { get; set; }
        [InverseProperty(nameof(Registration.CourseObject))]
        public virtual ICollection<Registration> RegistrationsCollection { get; set; }
        }

    [Table("[dbo].[Registrations]")]
    public class Registration
    {
        [Column("CourseId", Order = 1), Key]
        public Guid CourseId { get; set; }
        [Column("StudentId", Order = 2), Key]
        public Guid StudentId { get; set; }
        [Column("RegistrationDate"), Required]
        public DateTime RegistrationDate { get; set; }
        [ForeignKey(nameof(CourseId))]
        public virtual Course CourseObject { get; set; }
        [ForeignKey(nameof(StudentId))]
        public virtual Student StudentObject { get; set; }
    }  

    public DbSet<Student>       StudentsSet         { get; set; }
    public DbSet<Course>        CoursesSet          { get; set; }
    public DbSet<Registration>  RegistrationsSet    { get; set; }  

Using these objects, we may construct a query that identifies Registrations records for a student or a group of students:

                var recordSet = (   from students in ctx.StudentsSet
                                    join registrations in ctx.RegistrationsSet 
                                        on students.StudentId equals registrations.StudentId
                                    where students.LastName == "Petrov"
                                    select registrations).AsNoTracking();

Now, having an IQuerable instance identifying a set of Registration records, we may:
1. Delete from the database all records belonging to this set:  
     `recordSet.Delete();`  

2. Or update all the records in this set changing, for example, RegistrationDate:  
     `recordSet.Update(new { RegistrationDate = DateTime.UtcNow });`  

`Update(...)` extension requires a parameter of type `Object` (predefined or anonymous), which should have properties with names matching the names of the field(s) to be updated with the values that would replace values of the corresponding fields.

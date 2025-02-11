# PostgreSQL and .NET Tutorial

## Table of Contents

- [Display PostgreSQL Data](#display-postgresql-data)
- [Dapper.SqlBuilder](#dappersqlbuilder)
- [Insert Data Using Entity Framework](#insert-data-using-entity-framework)
- [Update Data Using Entity Framework](#update-data-using-entity-framework)
- [Delete Data Using Entity Framework](#delete-data-using-entity-framework)
- [Connecting to PostgreSQL Database](#connecting-to-postgresql-database)
- [CRUD Operations with Dapper](#crud-operations-with-dapper)
- [Executing Raw SQL Queries](#executing-raw-sql-queries)
- [Transactions in PostgreSQL](#transactions-in-postgresql)

---

## Display PostgreSQL Data

### Description:
Using PostgreSQL with Entity Framework (EF) allows you to query and display data from your PostgreSQL database. EF automatically maps C# objects to database tables, simplifying data interaction.

### Steps:
1. **Install NuGet Packages:**
   Install the necessary packages to use Entity Framework with PostgreSQL.
   ```bash
   PM > Install-Package Npgsql.EntityFramework
   PM > Install-Package EntityFramework
   ```

2. **Define Your Model:**
   Create a class representing the table structure in PostgreSQL.
   ```csharp
   public class Project
   {
       public int Id { get; set; }
       public string Name { get; set; }
       public string Description { get; set; }
   }
   ```

3. **Set Up DbContext:**
   Create a `DbContext` to interact with the database.
   ```csharp
   public class ApplicationDbContext : DbContext
   {
       public DbSet<Project> Projects { get; set; }
   }
   ```

4. **Query Data Using LINQ:**
   Fetch the data from the PostgreSQL database.
   ```csharp
   using (var context = new ApplicationDbContext())
   {
       var projects = context.Projects.ToList();
       // Display data
   }
   ```

[Back to Table of Contents](#table-of-contents)

---

## Dapper.SqlBuilder

### Description:
The Dapper.SqlBuilder library provides an easy way to build SQL queries dynamically. This is useful when you need to create complex queries based on conditions or user input.

### Steps:
1. **Install Dapper and SqlBuilder:**
   Install Dapper and the SqlBuilder extension.
   ```bash
   PM > Install-Package Dapper.SqlBuilder
   ```

2. **Create SQL Queries Dynamically:**
   Example of using `SqlBuilder` to dynamically build a query.
   ```csharp
   var builder = new SqlBuilder();
   var sql = builder
       .Select("id, name, description")
       .From("projects")
       .Where("name LIKE @name", new { name = "Project%" })
       .ToString();

   var result = connection.Query<Project>(sql);
   ```


[Back to Table of Contents](#table-of-contents)

---

## Insert Data Using Entity Framework

### Description:
Insert new data into the PostgreSQL database with Entity Framework by adding a new object to the DbSet and calling `SaveChanges()`.

### Steps:
1. **Add Data to DbContext:**
   Create a new object and add it to the database.
   ```csharp
   var newProject = new Project
   {
       Name = "New Project",
       Description = "This is a new project"
   };

   using (var context = new ApplicationDbContext())
   {
       context.Projects.Add(newProject);
       context.SaveChanges();
   }
   ```


[Back to Table of Contents](#table-of-contents)

---

## Update Data Using Entity Framework

### Description:
Update existing records in the PostgreSQL database using Entity Framework by querying the entity, modifying its properties, and saving the changes.

### Steps:
1. **Update Data in DbContext:**
   Fetch the entity and modify its properties.
   ```csharp
   using (var context = new ApplicationDbContext())
   {
       var project = context.Projects.FirstOrDefault(p => p.Id == 1);
       if (project != null)
       {
           project.Name = "Updated Project";
           project.Description = "Updated description";
           context.SaveChanges();
       }
   }
   ```


[Back to Table of Contents](#table-of-contents)

---

## Delete Data Using Entity Framework

### Description:
Delete records from the PostgreSQL database using Entity Framework by fetching the entity and calling `Remove()` followed by `SaveChanges()`.

### Steps:
1. **Delete Data from DbContext:**
   Fetch and remove the entity.
   ```csharp
   using (var context = new ApplicationDbContext())
   {
       var project = context.Projects.FirstOrDefault(p => p.Id == 1);
       if (project != null)
       {
           context.Projects.Remove(project);
           context.SaveChanges();
       }
   }
   ```


[Back to Table of Contents](#table-of-contents)

---

## Connecting to PostgreSQL Database

### Description:
Learn how to establish a connection between your .NET application and PostgreSQL using `Npgsql` for database communication.

### Steps:
1. **Install Npgsql:**
   Install the Npgsql package to interact with PostgreSQL.
   ```bash
   PM > Install-Package Npgsql
   ```

2. **Establish a Database Connection:**
   Create and open a connection to your PostgreSQL database.
   ```csharp
   var connString = "Host=localhost;Port=5432;Username=myuser;Password=mypassword;Database=mydatabase;";
   using (var conn = new NpgsqlConnection(connString))
   {
       conn.Open();
       // Database operations here
   }
   ```


[Back to Table of Contents](#table-of-contents)

---

## CRUD Operations with Dapper

### Description:
Dapper simplifies performing CRUD operations with PostgreSQL. Here’s how to create, read, update, and delete records using Dapper.

### Steps:
1. **Install Dapper:**
   Install the Dapper package to interact with PostgreSQL.
   ```bash
   PM > Install-Package Dapper
   ```

2. **Create Data Using Dapper:**
   Insert data using Dapper’s `Execute` method.
   ```csharp
   var insertQuery = "INSERT INTO projects (name, description) VALUES (@name, @description)";
   connection.Execute(insertQuery, new { name = "New Project", description = "Description" });
   ```

3. **Read Data Using Dapper:**
   Query data with Dapper’s `Query` method.
   ```csharp
   var projects = connection.Query<Project>("SELECT * FROM projects");
   ```

4. **Update Data Using Dapper:**
   Update records with Dapper’s `Execute` method.
   ```csharp
   var updateQuery = "UPDATE projects SET name = @name WHERE id = @id";
   connection.Execute(updateQuery, new { name = "Updated Project", id = 1 });
   ```

5. **Delete Data Using Dapper:**
   Delete records with Dapper’s `Execute` method.
   ```csharp
   var deleteQuery = "DELETE FROM projects WHERE id = @id";
   connection.Execute(deleteQuery, new { id = 1 });
   ```


[Back to Table of Contents](#table-of-contents)

---

## Executing Raw SQL Queries

### Description:
Execute raw SQL queries directly on the PostgreSQL database using Dapper for simple and flexible database interaction.

### Steps:
1. **Execute Raw SQL with Dapper:**
   Execute a custom SQL query using Dapper.
   ```csharp
   var rawQuery = "SELECT * FROM projects WHERE description LIKE @description";
   var projects = connection.Query<Project>(rawQuery, new { description = "%project%" });
   ```


[Back to Table of Contents](#table-of-contents)

---

## Transactions in PostgreSQL

### Description:
Learn how to use transactions to ensure atomic operations in PostgreSQL using Dapper or Entity Framework.

### Steps:
1. **Using Transactions in Dapper:**
   Start a transaction and commit or roll back changes.
   ```csharp
   using (var transaction = connection.BeginTransaction())
   {
       try
       {
           connection.Execute("INSERT INTO projects (name) VALUES (@name)", new { name = "Transactional Project" }, transaction);
           transaction.Commit();
       }
       catch
       {
           transaction.Rollback();
       }
   }
   ```


[Back to Table of Contents](#table-of-contents)


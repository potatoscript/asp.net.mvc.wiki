### home

|||
|---|---|
| ■ [Display PostgreSQL Data](#Display-PostgreSQL-Data) | Using PostgreSQL with Entity FrameWork |
| ■ [Dapper.SqlBuilder](#Dapper-SqlBuilder) | Dapper.SqlBuilder library provides various methods to build your SQL queries dynamically |


### Display-PostgreSQL-Data
[home](#home)
- Install ADO.NET provider and Entity FrameWork provider for postgreSQL
  - Use *package manager console* to do the installation
    `Tool -> Nuget Package Manager -> Package Manager Console`
  - Type the following inside the console:
    ```
       PM > Install-Package EntityFramework
       PM > Install-Package Npgsql.EntityFramework
    ``` 
- Create Database class : Database.cs
```c#
using Npgsql;
namespace ProjectManagement
{
    public class Database
    {
        public string table { get; set; }
        public string id { get; set; }
        public string project_name { get; set; }
        public string project_detail { get; set; }
        public Server server;
        private string sql;
        public NpgsqlDataReader data;
        public Database(string sql)
        {
            this.sql = sql;
        }
        public Database()
        {
            table = "td_tms";
            id = "id";
            project_name = "project_name";
            project_detail = "project_detail";
        }
        public void Open()
        {
            server = new Server();
            NpgsqlCommand query = new NpgsqlCommand(sql, server.conn);
            data = query.ExecuteReader();
        }
        public void Close()
        {
            server.conn.Close();
        }
    }
    public class Server
    {
        public NpgsqlConnection conn;
        public Server()
        {
            string connstring = String.Format(
                                    "Server={0};" + "Port={1};" + "UserId = {2};" + "Password = {3};" + " Database = {4};",
                                    " localhost", "5432", "ptr", "ptr", "ptr");
             conn = new NpgsqlConnection(connstring);
            conn.Open();
        }
    }
}
```
- Create Model : Models/ProjectModel.cs
```c#
   using System.Data.Entity;
   public class ProjectModel : DbContext
   {
       public List<ProjectModel> Project = new List<ProjectModel>();

       public string ProjectName { get; set; }
       public string ProjectDetail { get; set; }
   }
```
- Create Controller : ProjectController.cs
```c#
   public class ProjectController : Controller
    {
        public ActionResult Index()
        {
            ProjectModel list = new ProjectModel();

            string sql = "SELECT * FROM td_tms";
            Database db = new Database(sql);
            db.Open();
            if (db.data.HasRows)
            {
                while (db.data.Read())
                {
                    list.Project.Add(new ProjectModel { 
                           ProjectId = Int32.Parse(db.data[0].ToString()),
                           ProjectName = db.data[1].ToString(),
                           Pic = db.data[2].ToString() 
                    });
                    
                }
            }
            db.Close();

            List<ProjectModel> model = list.Project.ToList(); 

            return View(model);
        }
   }
```
- Create View 
  - you can access the database data via *Model* keyword
```cshtml
@model IEnumerable<ProjectManagement.Models.ProjectModel>
@{
    ViewBag.Title = "Home Page";
}
<p>
    @Html.ActionLink("Create New", "Create")
</p>
<table class="table" id="table_data">
    <tr>
        <th>
            Project Name
        </th>
        <th>
            Person in Charge
        </th>
        <th></th>
    </tr>
    @foreach (var item in Model)
    {
        if (item.Pic != null)
        {
            <tr>
                <td>
                    @item.ProjectName
                </td>
                <td>
                    @item.Pic
                </td>
                <td>
                    @Html.ActionLink("Edit", "Edit", new { id = item.ProjectId }) |
                    @Html.ActionLink("Details", "Details", new { id = item.ProjectId }) |
                    @Html.ActionLink("Delete", "Delete", new { id = item.ProjectId })
                </td>
            </tr>
        }
    }
</table>
```

### Dapper SqlBuilder
[home](#home)
```c#
using Dapper;
using System.Data;

using (IDbConnection dbConnection = Connection)
{
   dbConnection.Open();
   try
   {
     var builder = new SqlBuilder();
     builder.Select("CSV.csv_link_id");
     builder.Select("CSV.equipment_data_occurrence_date");
     builder.Select("CSV.equipment_id");
     builder.Select("EQT.equipment_name");
     builder.Select("CSV.telegram_kind");
     builder.Select("CSV.csv_path");
     builder.Select("NE.name as DocTypeName");
     builder.Select("NE.cd as DocTypeId");
     builder.Where("CSV.equipment_id LIKE @equipment_id");
     builder.AddParameters(new { @equipment_id = "%"+equipmentId+"%" });
     builder.Where("NE.cd BETWEEN @cd_min AND @cd_max", new { @cd_min = "51", @cd_max = "55" });           
     builder.LeftJoin("m_equipment EQT ON EQT.equipment_id = CSV.equipment_id ");
     builder.LeftJoin("m_name NE ON NE.sub_attr1 = CSV.telegram_kind::varchar(2) ");

     var builderTemplate = builder.AddTemplate("Select /**select**/ from t_equipment_csv_link CSV /**leftjoin**/ /**where**/");

     return dbConnection.Query<EquipmentCSVLinkEntity>(builderTemplate.RawSql, builderTemplate.Parameters);
  }
  catch (Exception ex)
  {
     this.logger.LogError(ex, ex.Message, null);
     throw ex;
  }
}
```
```C#

 protected readonly string connectionString;

        protected readonly string schemaName;

        /// <summary>
        /// コンストラクタ
        /// </summary>
        protected RepositoryBase()
        {
            var connectionStrTemplate = Environment.GetEnvironmentVariable("POSTGRESQLCONNSTR_PostgreSQL");
            var dbHost = Environment.GetEnvironmentVariable("IOTRMS_RDB_HOST_NAME");
            var dbName = Environment.GetEnvironmentVariable("IOTRMS_RDB_DB_NAME");
            var dbUser = Environment.GetEnvironmentVariable("IOTRMS_RDB_USER_NAME");
            var dbPassword = Environment.GetEnvironmentVariable("IOTRMS_RDB_USER_PASSWORD");
            this.schemaName = Environment.GetEnvironmentVariable("IOTRMS_RDB_SCHEMA_NAME");

            // Server={0};Database={1];Port=5432;User Id={2};Password={3};
            this.connectionString = string.Format(connectionStrTemplate, dbHost, dbName, dbUser, dbPassword);
        }

/// <summary>
/// postgresqlの接続クラスを取得する
/// </summary>
protected IDbConnection Connection
{
   get { return new NpgsqlConnection(this.connectionString); }
}
```















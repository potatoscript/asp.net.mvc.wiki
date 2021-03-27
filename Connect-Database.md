### home

|||
|---|---|
| ■ [Display PostgreSQL Data](#Display-PostgreSQL-Data) | Using PostgreSQL with Entity FrameWork |

[home](#home)
### Display-PostgreSQL-Data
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
                    list.Project.Add(new ProjectModel { ProjectId = Int32.Parse(db.data[0].ToString()) });
                    list.Project.Add(new ProjectModel { ProjectName = db.data[1].ToString() });
                    list.Project.Add(new ProjectModel { Pic = db.data[2].ToString() });
                    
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
















ASP.NET MVC is a web framework based on Mode-View-Controller (MVC) architecture. Developers can build dynamic web applications using ASP.NET MVC framework that enables a clean separation of concerns, fast development, and TDD friendly.

* Download and Install the following from Extensions and Updates
  - Web Essentials
  - Productivity Power Tools

* Create a Model called Project.cs to represent the state or behavior of our application
```c#
   namespace MyProject.Models
   {
      public class Project
      {
         // type prop + tab tab to help you key in the properties
         public int Id{ get; set;}
         public string Name{ get; set;}
      }
   }
``` 
* Create a Controller called ListProjectController.cs
```c#
   using System.Web.Mvc;
   using MyProject.Models;
   namespace MyProject.Controllers
   {
       public class ListProjectController : Controller
       {
           // GET: ListProject
            
           public ActionResult ListProject()
           {
               var project = new Project() { Name = "Project A" };
               return View(project);
               // you can use return new ViewResult(); instead of return View(project);
               // that mean you can change the ActionResult() to ViewResult()
           }
       }
   }
```
`NOTE:you can switch between Views and Controller by pressing [ctrl]+[Tab]`
* Create a Views called ListProject.cshtml under Project Folder Views -> Project -> right click to Add View
  - View name : ListProject
  - Use a layout page: select ProjectName -> Views -> Shared -> _Layout.cshtml
    (it is a master page to let you have the same look and feel)
  - click Add and you will have the output as below `ListProject.cshtml`
```cshtml
   @model MyProject.Models.Project
   @{
       ViewBag.Title = "ListProject";
       Layout = "~/Views/Shared/_Layout.cshtml";
   }

   <h2>@Model.Name </h2>
```
* Let add the bootstrap css style to the project called `bootstrap-lumen.css`
  - Go to https://bootswatch.com/
  - Click `Themes` -> `Lumen` -> `Lumen` -> `bootstrap.css` to download the css file 
  - rename the file to `bootstrap-lumen.css` and move it to our project under `Content` folder
  - Open the BundleConfig.cs under `App_Start` folder and change the line to `"~/Content/bootstrap-lumen.css",`
```c#
namespace MyProject
{
    public class BundleConfig
    {
        // For more information on bundling, visit https://go.microsoft.com/fwlink/?LinkId=301862
        public static void RegisterBundles(BundleCollection bundles)
        {
            bundles.Add(new ScriptBundle("~/bundles/jquery").Include(
                        "~/Scripts/jquery-{version}.js"));

            bundles.Add(new ScriptBundle("~/bundles/jqueryval").Include(
                        "~/Scripts/jquery.validate*"));

            // Use the development version of Modernizr to develop with and learn from. Then, when you're
            // ready for production, use the build tool at https://modernizr.com to pick only the tests you need.
            bundles.Add(new ScriptBundle("~/bundles/modernizr").Include(
                        "~/Scripts/modernizr-*"));

            bundles.Add(new ScriptBundle("~/bundles/bootstrap").Include(
                      "~/Scripts/bootstrap.js"));

            bundles.Add(new StyleBundle("~/Content/css").Include(
                      "~/Content/bootstrap-lumen.css",
                      "~/Content/site.css"));
        }
    }
}
``` 
* The List of Action Results:

| Type | Helper Method | 
|-----|-----|
| ViewResult | View() |
| PartialViewResult | PartialView()  
| ContentResult | Content() | 
| RedirectResult | Redirect() |
| RedirectToRouteResult | RedirectToAction()|
| JsonResult | Json() |
| FileResult | File() |
| HttpNotFoundResult | HttpNotFound() |
| EmptyResult ||

* Example of using RedirectToAction()
```c#
    public ActionResult ListProject()
    {
        var project = new Project() { Name = "Project A" };
       
        return RedirectToAction("Index","Home", new {page=1, sortBy="name"}); 
       // Index = actionName, Home = controller -> redirect to page HOME
    }
```
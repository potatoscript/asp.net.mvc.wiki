- Create a viewModel (Project.cs) in Models folder. We use Models folder for only domain class
```c#
  public class Project
  {
     public int Id { get; set; }
     public string Name { get; set; }
  }
```
- We put ViewModel in the separate folder. Let create a new folder and call it ViewModels
  and add a new class called MyProjectViewModel as a convention we use the ViewModel at the end of the class name
```c#
   using myProject.Models;
   public class MyProjectViewModel
   {
       public Project Project { get; set;}
       public List<Task> Tasks { get; set; }
   }
```
- Next go to the Controller and add a list of Tasks for the project
```c#
        public ActionResult ListProject()
        {
            var project = new Project() { Name = "Project A" };
            
            var tasks = new List<Task>
            {
                new Task { Name = "Task 1"},
                new Task { Name = "Task 2"}
            };

            var viewModel = new MyProjectViewModel
            {
                Project = project,
                Tasks = tasks
            };

            return View(viewModel);
        }
```
- Finally change the `@model tms.Models.Project` to `@model tms.ViewModels.MyProjectViewModel`
  and `@Model.Name` to `@Model.Project.Name`
```cshtml
   @model tms.ViewModels.MyProjectViewModel
   @{
       ViewBag.Title = "ListProject";
       Layout = "~/Views/Shared/_Layout.cshtml";
   }
   <h2>@Model.Project.Name </h2>
```
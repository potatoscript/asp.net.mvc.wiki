- with the razor view you can write c# code inside the html file
- to display the list of task in the html with Razor view
```cshtml
   @model tms.ViewModels.MyProjectViewModel
   @{
       ViewBag.Title = "ListProject";
       Layout = "~/Views/Shared/_Layout.cshtml";
   }
   <h2>@Model.Project.Name </h2>
   @if(Model.Tasks.Count == 0)
   {
       <p> No Task available </p>
   }else{
     <ul>
        @foreach (var task in Model.Tasks)
　      {
           <li>@task.Name</li>
        }
     </ul>　
   }
```
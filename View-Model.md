# **📌 Using ViewModels in ASP.NET MVC**  


## **📌 What is a ViewModel?**  
A **ViewModel** is like a **custom data container** 🎁 that holds only the necessary information for a view. Instead of using a database model directly, we create a ViewModel **to control what data is shown** in the view.  

### **🎯 Why Use a ViewModel?**  
✅ **Keeps Views Clean** – Only include the data needed for the view  
✅ **Prevents Overloading Models** – No need to pass unnecessary data  
✅ **Combines Multiple Models** – Pass multiple pieces of data at once  

---

## **📌 Example: Displaying Student Information with Class Name**  
Let's say we have two database models:  
1. `Student` (holds student details)  
2. `Classroom` (holds class details)  

---

### **Step 1️⃣: Create the Models**  

🔹 **Open `Models/Student.cs`** and add:  
```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
    public int ClassId { get; set; } // Foreign Key
}
```

🔹 **Open `Models/Classroom.cs`** and add:  
```csharp
public class Classroom
{
    public int Id { get; set; }
    public string ClassName { get; set; }
}
```

🧐 **Problem:** We want to display **both Student and Classroom details** in one view, but these are separate models.  

🛠 **Solution:** Use a **ViewModel**! 🎉  

---

### **Step 2️⃣: Create a ViewModel**  

🔹 **Go to `Models` folder → Add a new class → Name it `StudentViewModel.cs`**  

```csharp
public class StudentViewModel
{
    public string StudentName { get; set; }
    public int StudentAge { get; set; }
    public string ClassName { get; set; } // Extra field from Classroom
}
```
🔹 **Why this works?**  
- `StudentViewModel` **combines data** from both `Student` and `Classroom`  
- The **view will only receive necessary data**  

---

### **Step 3️⃣: Modify the Controller**  

🔹 **Go to `Controllers/HomeController.cs`** and modify it to use `StudentViewModel`:  

```csharp
public class HomeController : Controller
{
    public ActionResult StudentInfo()
    {
        // Mock Data (In real case, fetch from database)
        var student = new Student { Name = "Lucy", Age = 10, ClassId = 1 };
        var classroom = new Classroom { Id = 1, ClassName = "Grade 5 - A" };

        // Fill the ViewModel
        var viewModel = new StudentViewModel
        {
            StudentName = student.Name,
            StudentAge = student.Age,
            ClassName = classroom.ClassName
        };

        return View(viewModel);
    }
}
```
✅ **This method:**  
- Creates a `Student` and `Classroom`  
- **Transfers the data into the `StudentViewModel`**  
- **Passes the ViewModel to the view**  

---

### **Step 4️⃣: Create the View**  

🔹 **Go to `Views/Home` → Add a new View → Name it `StudentInfo.cshtml`**  
🔹 **Write the following code:**  

```html
@model StudentViewModel

<h2>Student Information 🏫</h2>

<p><strong>Name:</strong> @Model.StudentName</p>
<p><strong>Age:</strong> @Model.StudentAge</p>
<p><strong>Class:</strong> @Model.ClassName</p>
```

---

## **📌 Running the ViewModel in Action**  

1️⃣ **Run the app** and go to 👉 `http://localhost/Home/StudentInfo`  
2️⃣ **You should see:**  
```
Student Information 🏫
Name: Lucy
Age: 10
Class: Grade 5 - A
```

---

## **📌 Summary**  
✅ **ViewModels combine multiple models** into one object  
✅ **Only necessary data is passed to the view**  
✅ **Prevents using database models directly in views**  


---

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
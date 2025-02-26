# **🛠️ Working with Models in ASP.NET MVC**  


## **📌 What is a Model?**  
A **Model** is like a **box📦 that holds data**. It represents the **real-world information** that our web app works with.  

Think of it this way:  
- 🏠 **Controller** → Thinks 🤔 (Processes the data)  
- 🎨 **View** → Shows 📺 (Displays the data)  
- 📦 **Model** → Stores 📊 (Holds the data)  

Example of **Models in Real Life:**  
- 🧑‍🎓 **Student Model** → Name, Age, Grade  
- 📚 **Book Model** → Title, Author, Price  
- 🍔 **Food Model** → Name, Calories, Price  

---

## **📌 Creating a Model in ASP.NET MVC**  

### **Step 1️⃣: Add a Model Class**  
🔹 **Go to the `Models` folder → Right-click → Add → Class**  
📌 **Name the file:** `Student.cs`  

✍ **Write this code inside `Student.cs`:**  
```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}
```
✅ This Model represents a **Student** with three properties:  
- `Id` → Unique number for the student  
- `Name` → The student’s name  
- `Age` → The student’s age  

---

## **📌 Using the Model in a Controller**  

### **Step 2️⃣: Modify the Controller to Send Data**  
🔹 **Open `HomeController.cs`** (inside the `Controllers` folder)  
🔹 **Modify the `Index` action to use the Model**  

```csharp
public class HomeController : Controller
{
    public ActionResult Index()
    {
        // Creating a new student object
        Student student = new Student
        {
            Id = 1,
            Name = "Lucy",
            Age = 10
        };

        return View(student);
    }
}
```
✅ The controller **creates a student object** and **sends it** to the View.

---

## **📌 Using the Model in a View**  

### **Step 3️⃣: Modify the View to Display Data**  
🔹 **Open `Views/Home/Index.cshtml`**  
🔹 **Add this code inside the file:**  
```html
@model Student

<h2>Student Information 📚</h2>
<p>👩‍🎓 Name: @Model.Name</p>
<p>🎂 Age: @Model.Age</p>
```
✅ Now, when you visit `http://localhost/Home/Index`, it will display:  
```
Student Information 📚
👩‍🎓 Name: Lucy
🎂 Age: 10
```

---

## **📌 Using a List of Models (Multiple Students)**  
Instead of **one** student, let's create **multiple students**.

🔹 **Modify Controller (`HomeController.cs`)**  
```csharp
public class HomeController : Controller
{
    public ActionResult Index()
    {
        // Creating a list of students
        List<Student> students = new List<Student>
        {
            new Student { Id = 1, Name = "Lucy", Age = 10 },
            new Student { Id = 2, Name = "John", Age = 12 },
            new Student { Id = 3, Name = "Emma", Age = 11 }
        };

        return View(students);
    }
}
```

🔹 **Modify View (`Index.cshtml`)**  
```html
@model List<Student>

<h2>Student List 📚</h2>
<table border="1">
    <tr>
        <th>👩‍🎓 Name</th>
        <th>🎂 Age</th>
    </tr>
    @foreach (var student in Model)
    {
        <tr>
            <td>@student.Name</td>
            <td>@student.Age</td>
        </tr>
    }
</table>
```
✅ Now, when you visit `http://localhost/Home/Index`, it will display:  

| 👩‍🎓 Name | 🎂 Age |
|-----------|--------|
| Lucy      | 10     |
| John      | 12     |
| Emma      | 11     |

---

## **📌 Validating User Input in the Model**  
🔹 What if we want to **prevent empty names** or **set an age limit**? We use **Data Annotations**.  

✍ **Modify `Student.cs`:**  
```csharp
using System.ComponentModel.DataAnnotations;

public class Student
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Name is required!")]
    public string Name { get; set; }

    [Range(5, 18, ErrorMessage = "Age must be between 5 and 18!")]
    public int Age { get; set; }
}
```
✅ Now:  
- If the name is empty, it shows: **"Name is required!"**  
- If the age is below 5 or above 18, it shows: **"Age must be between 5 and 18!"**  

---

## **📌 Summary**  
✅ A **Model** is a class that holds data.  
✅ We use the **Controller** to create and send Model data to a **View**.  
✅ **View** displays the Model data using Razor syntax (`@Model`).  
✅ We can create **lists** of Models and loop through them.  
✅ **Data Annotations** help validate input.  


---

```c#
public class ProjectModel
    {
        //type prop and tab tab
        //represent state and behaviour of our application
        [Display(Name = "Project ID")]
        [Range(100000, 999999, ErrorMessage = "You need to enter a valid Project id")]
        public int ProjectId { get; set; }

        [Display(Name = "Project Name")]
        [Required(ErrorMessage = "You need to give your Project Name")]
        public string ProjectName { get; set; }

        [Display(Name = "Person In Charge")]
        [Required(ErrorMessage = "You need to give your Person In Charge")]
        public string Pic { get; set; }

        [Display(Name = "Password")]
        [Required(ErrorMessage = "You must have a password.")] 
        [DataType(DataType.Password)]
        [StringLength(100, MinimumLength = 10, ErrorMessage = "You need to provide a long enough password." )]
        public string Password { get; set; }

        [Display(Name = "Confrim Password")]
        [Compare("Password", ErrorMessage = "The Password and Confirm Password do not match.")]
        public string ConfirmPassword { get; set; } 

        [DataType(DataType.EmailAddress)] 
        [Display(Name = "Email Address")]
        [Required(ErrorMessage = "You need to give your Email address")]
        public string EmailAddress { get; set; }

        [Display(Name = "Confrim Email")]
        [Compare("EmailAddress", ErrorMessage = "The Email and Confirm Email must match.")]
        public string ConfirmEmail { get; set; }

    }
```
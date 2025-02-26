# **🎨 Creating Views with Razor in ASP.NET MVC**  

## **📌 What is a View?**  
A **View** is like a **display screen** on a phone 📱—it shows the user what they need to see! In ASP.NET MVC, a View is an **HTML file** with **Razor syntax**, which helps us write C# code inside HTML.

Think of it like this:  
- 🏠 **Controller** → Thinks 🤔 (Processes the data)  
- 🖥️ **View** → Shows 📺 (Displays the result)  

---

## **📌 What is Razor?**  
Razor is a **special language** that lets you mix **C# code** inside an HTML file. It helps make web pages dynamic and interactive.  

### **💡 Example:**  
🔹 Normal **HTML page**  
```html
<h1>Welcome to My Website</h1>
<p>Today’s date is: 2025-02-26</p>
```
🔹 **HTML + Razor** (Dynamic)  
```html
<h1>Welcome to My Website</h1>
<p>Today’s date is: @DateTime.Now.ToShortDateString()</p>
```
✅ Now the date **automatically updates** every day! 🚀  

---

## **📌 Creating a View in ASP.NET MVC**  

### **Step 1️⃣: Create a Controller**  
A Controller handles requests and passes data to the View.  

🔹 **Go to `Controllers` Folder → Add a New Controller**  
```csharp
public class HomeController : Controller
{
    public ActionResult Index()
    {
        return View();
    }
}
```
📌 `View();` means **"Find and load the matching view file"**.

---

### **Step 2️⃣: Create a View File**  
🔹 **Go to `Views` Folder → Right-click `Home` Folder → Add → View**  
📌 **Name:** `Index.cshtml` (It must match the `Index()` action in the controller)

---

### **Step 3️⃣: Write Razor Code Inside the View**  
```html
@{
    ViewBag.Title = "Home Page";
}

<h1>Welcome to My ASP.NET MVC Page! 🎉</h1>
<p>Today’s date is: @DateTime.Now.ToLongDateString()</p>
```
✅ Now, visiting `http://localhost/Home/Index` will display the **date dynamically**!

---

## **📌 Passing Data from Controller to View**  
A View **does not** think by itself—it needs **data** from the Controller. We use **ViewBag**, **ViewData**, or a **Model** to send data.

### **1️⃣ Using ViewBag (Easiest Way)**
🔹 **Modify Controller:**
```csharp
public class HomeController : Controller
{
    public ActionResult Index()
    {
        ViewBag.Message = "Hello, MVC Learner!";
        return View();
    }
}
```
🔹 **Modify View (`Index.cshtml`):**
```html
<h1>@ViewBag.Message</h1>
```
✅ Output:  
```
Hello, MVC Learner!
```

---

### **2️⃣ Using ViewData**
🔹 **Modify Controller:**
```csharp
public class HomeController : Controller
{
    public ActionResult Index()
    {
        ViewData["Greeting"] = "Welcome to ASP.NET MVC!";
        return View();
    }
}
```
🔹 **Modify View (`Index.cshtml`):**
```html
<h1>@ViewData["Greeting"]</h1>
```
✅ Output:  
```
Welcome to ASP.NET MVC!
```

---

### **3️⃣ Using a Model (Best Practice)**
Instead of ViewBag or ViewData, we use a **Model** to send structured data.

🔹 **Step 1: Create a Model (Go to `Models` Folder → Add New Class)**
```csharp
public class User
{
    public string Name { get; set; }
    public int Age { get; set; }
}
```

🔹 **Step 2: Modify Controller**
```csharp
public class HomeController : Controller
{
    public ActionResult Index()
    {
        User user = new User { Name = "Lucy", Age = 25 };
        return View(user);
    }
}
```

🔹 **Step 3: Modify View (`Index.cshtml`)**
```html
@model User

<h1>Welcome, @Model.Name! 🎉</h1>
<p>Your age is: @Model.Age</p>
```
✅ Output:  
```
Welcome, Lucy! 🎉
Your age is: 25
```

---

## **📌 Loops & Conditions in Razor Views**  
You can **loop through data** or **check conditions** inside Views!

### **🔄 Loop Example (Displaying a List of Items)**
🔹 **Controller:**
```csharp
public class HomeController : Controller
{
    public ActionResult Index()
    {
        List<string> fruits = new List<string> { "🍎 Apple", "🍌 Banana", "🍒 Cherry" };
        return View(fruits);
    }
}
```

🔹 **View (`Index.cshtml`)**
```html
@model List<string>

<h2>Fruits List 🍇</h2>
<ul>
    @foreach (var fruit in Model)
    {
        <li>@fruit</li>
    }
</ul>
```
✅ Output:  
```
Fruits List 🍇
- 🍎 Apple
- 🍌 Banana
- 🍒 Cherry
```

---

### **✅ Conditional Example (If-Else Statements)**
🔹 **Controller:**
```csharp
public class HomeController : Controller
{
    public ActionResult Index()
    {
        int score = 85;
        ViewBag.Score = score;
        return View();
    }
}
```

🔹 **View (`Index.cshtml`):**
```html
<p>Your score: @ViewBag.Score</p>

@if (ViewBag.Score >= 80)
{
    <p>🎉 Congratulations! You passed! 🎉</p>
}
else
{
    <p>😢 Sorry, try again!</p>
}
```
✅ Output (If Score = 85):  
```
Your score: 85  
🎉 Congratulations! You passed! 🎉
```

---

## **📌 Summary**  
✅ A **View** is an HTML page that displays content.  
✅ **Razor** allows C# code inside Views using `@` syntax.  
✅ Data can be passed using **ViewBag, ViewData, or a Model**.  
✅ You can use **loops** and **if-else conditions** inside Views.  



---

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
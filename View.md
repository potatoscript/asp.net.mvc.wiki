# **📌 Understanding Views and Layouts in ASP.NET MVC**  

## **1️⃣ What Are Views?**  
In **ASP.NET MVC**, a **View** is an **HTML file with C# code** that displays data to the user.  
- It **shows** what the user sees in their **browser**.  
- It is stored in the **`Views`** folder.  
- It uses the **Razor syntax** to mix **HTML + C# code**.  

✅ **Example of a simple View (`Index.cshtml`):**  
```html
@{
    ViewBag.Title = "Home Page";
}

<h1>Welcome to My MVC App!</h1>
<p>This is the homepage.</p>
```
- **`@{}`** → Razor syntax to write C# code.  
- **`ViewBag.Title`** → Sets the title of the page.  
- **`<h1>` and `<p>`** → HTML elements to show text.  

---

# **2️⃣ Where Are Views Stored?**
📌 **All Views are in the `Views` folder.**  
Inside `Views`, there is a folder for each Controller.  

📂 `Views/`  
  ├── 📂 `Home/`  _(For HomeController)_  
  │      ├── `Index.cshtml`  
  │      ├── `About.cshtml`  
  │      ├── `Contact.cshtml`  
  ├── 📂 `Product/`  _(For ProductController)_  
  │      ├── `List.cshtml`  
  │      ├── `Details.cshtml`  

---

# **3️⃣ How MVC Finds the View**
When you visit **`/Home/Index`**, MVC will:  
1. **Look for `HomeController`**  
2. **Find the `Index` action**  
3. **Look for `Views/Home/Index.cshtml`**  
4. **Show the HTML page**  

---

# **4️⃣ What Are Layouts?**
A **Layout** is a **shared HTML template** used by multiple pages.  
- It **prevents code duplication**.  
- It has a **header, footer, and navigation bar**.  
- It uses `@RenderBody()` to **insert content from different views**.  

📌 **All Layouts are in the `Views/Shared/` folder.**  
📌 The default Layout file is **`_Layout.cshtml`**.  

✅ **Example of a Layout (`_Layout.cshtml`):**  
```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
</head>
<body>
    <header>
        <h1>My Website</h1>
        <nav>
            <a href="/">Home</a> |
            <a href="/Product/List">Products</a> |
            <a href="/Contact">Contact</a>
        </nav>
    </header>

    <div>
        @RenderBody() <!-- This is where page content goes -->
    </div>

    <footer>
        <p>© 2025 My Website</p>
    </footer>
</body>
</html>
```
✅ **Key Parts Explained:**  
- **`@ViewBag.Title`** → Page title.  
- **Navigation bar** → Links to pages.  
- **`@RenderBody()`** → Inserts content from Views (like `Index.cshtml`).  

---

# **5️⃣ How to Use a Layout in a View**
Every View should **use** a Layout to **keep a consistent design**.  

✅ **Example (`Index.cshtml` uses `_Layout.cshtml`):**  
```html
@{
    Layout = "~/Views/Shared/_Layout.cshtml"; <!-- Tell MVC to use the layout -->
}

<h1>Welcome!</h1>
<p>This is the homepage.</p>
```

🎉 Now, `Index.cshtml` will be displayed **inside `_Layout.cshtml`**!  

---

# **6️⃣ Using `@RenderSection()` for Extra Content**
Sometimes, pages need **extra sections** like **scripts or sidebars**.  
📌 We can use **`@RenderSection()`** in the Layout file.  

✅ **Modify `_Layout.cshtml` to add `@RenderSection()`**:  
```html
<div>
    @RenderBody() <!-- Main content -->
</div>

@RenderSection("Scripts", required: false) <!-- Extra scripts go here -->
```

✅ **Use `@section Scripts` in a View:**  
```html
@section Scripts {
    <script>
        alert("Welcome to the homepage!");
    </script>
}
```
🎉 **Now, each page can have its own JavaScript inside `@section Scripts`!**  

---

# **7️⃣ Passing Data to Views**
There are **3 ways** to send data from the Controller to the View:  
1. **Using `ViewBag`**  
2. **Using `ViewData`**  
3. **Using `Model`**  

### **📌 Method 1: ViewBag**
`ViewBag` is a **dynamic object** that stores data temporarily.  

✅ **Controller (`HomeController.cs`)**:  
```csharp
public ActionResult Index()
{
    ViewBag.Message = "Hello from ViewBag!";
    return View();
}
```

✅ **View (`Index.cshtml`)**:  
```html
<h1>@ViewBag.Message</h1>
```
🎉 **Output:** `Hello from ViewBag!`  

---

### **📌 Method 2: ViewData**
`ViewData` is a **dictionary** used to send data.  

✅ **Controller (`HomeController.cs`)**:  
```csharp
public ActionResult Index()
{
    ViewData["Message"] = "Hello from ViewData!";
    return View();
}
```

✅ **View (`Index.cshtml`)**:  
```html
<h1>@ViewData["Message"]</h1>
```
🎉 **Output:** `Hello from ViewData!`  

---

### **📌 Method 3: Model**
Using a `Model` is **the best way** to pass data.  

✅ **Create a Model (`MessageModel.cs`)**:  
```csharp
namespace MyMvcApp.Models
{
    public class MessageModel
    {
        public string Text { get; set; }
    }
}
```

✅ **Modify Controller (`HomeController.cs`)**:  
```csharp
public ActionResult Index()
{
    var model = new MessageModel { Text = "Hello from Model!" };
    return View(model);
}
```

✅ **Modify View (`Index.cshtml`)**:  
```html
@model MyMvcApp.Models.MessageModel
<h1>@Model.Text</h1>
```
🎉 **Output:** `Hello from Model!`  

---

# **8️⃣ Creating a View with Dynamic Data**
📌 **Example: Displaying a List of Products**  

✅ **Modify Controller (`ProductController.cs`)**:  
```csharp
public ActionResult List()
{
    var products = new List<Product>
    {
        new Product { Name = "Laptop", Price = 800, Category = "Electronics" },
        new Product { Name = "Table", Price = 150, Category = "Furniture" }
    };

    return View(products);
}
```

✅ **Modify View (`List.cshtml`)**:  
```html
@model List<MyMvcApp.Models.Product>

<h1>Product List</h1>

<table>
    <tr>
        <th>Name</th>
        <th>Price</th>
        <th>Category</th>
    </tr>

    @foreach (var item in Model)
    {
        <tr>
            <td>@item.Name</td>
            <td>@item.Price</td>
            <td>@item.Category</td>
        </tr>
    }
</table>
```

🎉 **Now, `/Product/List` will show a table of products!**  

---

# **🎯 Summary**
✅ **Views** → Display data (`Views/` folder)  
✅ **Layouts** → Reusable page structure (`Views/Shared/_Layout.cshtml`)  
✅ **RenderBody()** → Inserts View content inside Layout  
✅ **RenderSection()** → Adds extra sections (e.g., JavaScript)  
✅ **ViewBag, ViewData, Model** → Send data from Controller to View  


---

### home
|||
|---|---|
|■ [htmlAttributes](#Attribute)||
|■ [Create View](#Create-View)||

[home](#home)
### Attribute
- label
```cshtml
@Html.LabelFor(model => model.DueDate, htmlAttributes: new { @class = "control-label col-md-2" })
```
- textEditor
```cshtml
@Html.EditorFor(model => model.DueDate, new { htmlAttributes = new { @class = "form-control", autoComplete = "off" } })
```


[home](#home)
### Create-View
- Select the Controller Method Name and right click to Add View
- The `@Html.Label(model => model.FirstName` will take the name from the `Display name` as set in the Model . It is your label text
- The `@Html.EditorFor(model => model.Password` will detect the `[DataType(DataType.Password)]` as provided in the Model as well.
- The `@Html.ValidationMessageFor` is the `[Required(ErrorMessage = "You must have a password.")] `
```c#
@model ProjectManagement.Models.ProjectModel

@{
    ViewBag.Title = "New";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
<h2>New</h2>
@using (Html.BeginForm()) 
{
    @Html.AntiForgeryToken()

    @Html.EditorForModel() <!-- you can use EditorForModel for the quick view making -->

    @*<div class="form-horizontal">
        <h4>ProjectModel</h4>
        <hr />
        @Html.ValidationSummary(true, "", new { @class = "text-danger" })
        <div class="form-group">
            @Html.LabelFor(model => model.ProjectId, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.ProjectId, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.ProjectId, "", new { @class = "text-danger" })
            </div>
        </div>
        <div class="form-group">
            @Html.LabelFor(model => model.ProjectName, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.ProjectName, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.ProjectName, "", new { @class = "text-danger" })
            </div>
        </div>
        <div class="form-group">
            @Html.LabelFor(model => model.Pic, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.Pic, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.Pic, "", new { @class = "text-danger" })
            </div>
        </div>
        <div class="form-group">
            @Html.LabelFor(model => model.DueDate, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.DueDate, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.DueDate, "", new { @class = "text-danger" })
            </div>
        </div>
        <div class="form-group">
            @Html.LabelFor(model => model.ProjectDetail, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.EditorFor(model => model.ProjectDetail, new { htmlAttributes = new { @class = "form-control" } })
                @Html.ValidationMessageFor(model => model.ProjectDetail, "", new { @class = "text-danger" })
            </div>
        </div>
        <div class="form-group">
            <div class="col-md-offset-2 col-md-10">
                <input type="submit" value="Create" class="btn btn-default" />
            </div>
        </div>
    </div>*@
}
<div>
    @Html.ActionLink("Back to List", "Index")
</div>
@section Scripts {
    @Scripts.Render("~/bundles/jqueryval")
}
```

[home](#home)
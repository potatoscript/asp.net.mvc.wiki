# **📌 CRUD Operations in ASP.NET MVC**  
*(Create, Read, Update, Delete)*  

## **🚀 What is CRUD?**  
CRUD stands for:  
- **C** – Create (Add new data)  
- **R** – Read (Retrieve data)  
- **U** – Update (Modify existing data)  
- **D** – Delete (Remove data)  

In ASP.NET MVC, we perform CRUD operations using:  
✅ **Models** → Represents data  
✅ **Controllers** → Handles logic  
✅ **Views** → Displays data  

---

# **1️⃣ Setting Up the Project**
### **📌 Step 1: Create an ASP.NET MVC Project**
1. Open **Visual Studio**  
2. Click **File → New → Project**  
3. Select **ASP.NET Web Application (.NET Framework)**  
4. Choose **MVC**  
5. Click **Create**  

🎉 **Your MVC project is ready!**  

---

# **2️⃣ Setting Up the Database**
### **📌 Step 2: Install Entity Framework**
We need **Entity Framework (EF)** to interact with the database.  

📌 **Go to**: `Tools → NuGet Package Manager → Manage NuGet Packages for Solution`  
📌 **Install**: `EntityFramework`  

---

# **3️⃣ Creating the Model**
A **model** represents data in our application.  

### **📌 Step 3: Create the Model**
1. Go to **Models** folder  
2. Create a new class **`Product.cs`**  
3. Add the following code:  

```csharp
using System.ComponentModel.DataAnnotations;

namespace MyMvcApp.Models
{
    public class Product
    {
        [Key] // Primary key
        public int Id { get; set; }

        [Required(ErrorMessage = "Product Name is required.")]
        public string Name { get; set; }

        [Range(1, 10000, ErrorMessage = "Price must be between 1 and 10,000.")]
        public decimal Price { get; set; }

        [Required(ErrorMessage = "Category is required.")]
        public string Category { get; set; }
    }
}
```

✅ **What does this do?**  
- `Id` → **Primary Key**  
- `Name` → **Required field**  
- `Price` → **Must be between 1 and 10,000**  
- `Category` → **Required field**  

---

# **4️⃣ Creating the Database Context**
To connect to the database, we need a **DbContext**.  

### **📌 Step 4: Create the DbContext**
1. Go to **Models** folder  
2. Create a new class **`ApplicationDbContext.cs`**  
3. Add the following code:  

```csharp
using System.Data.Entity;

namespace MyMvcApp.Models
{
    public class ApplicationDbContext : DbContext
    {
        public DbSet<Product> Products { get; set; }
    }
}
```

✅ **What does this do?**  
- **`DbContext`** → Manages database operations  
- **`DbSet<Product>`** → Represents the `Products` table  

---

# **5️⃣ Setting Up the Database Connection**
### **📌 Step 5: Configure Database Connection**
1. Open **`Web.config`**  
2. Find **`<connectionStrings>`**  
3. Replace it with:  

```xml
<connectionStrings>
    <add name="ApplicationDbContext" 
         connectionString="Server=(localdb)\mssqllocaldb;Database=MyMvcAppDB;Trusted_Connection=True;" 
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

✅ **Now, the database is set up!**  

---

# **6️⃣ Creating the Controller**
### **📌 Step 6: Create a Controller**
1. Go to **Controllers** folder  
2. Right-click → **Add → Controller**  
3. Choose **MVC 5 Controller with Views using Entity Framework**  
4. Select **Model: Product**  
5. Select **Data Context: ApplicationDbContext**  
6. Click **Add**  

🚀 **Visual Studio automatically generates:**  
- **CRUD actions (Create, Read, Update, Delete)**  
- **Views (Razor files in `/Views/Product`)**  

---

# **7️⃣ Understanding the Controller**
Open **`ProductController.cs`**. Here’s what it does:  

### **📌 Reading (Displaying All Products)**
```csharp
public ActionResult Index()
{
    using (ApplicationDbContext db = new ApplicationDbContext())
    {
        var products = db.Products.ToList();
        return View(products);
    }
}
```

✅ **This fetches all products from the database and sends them to the view.**  

---

# **8️⃣ Creating the Views**
### **📌 Step 7: Create an Index View**
1. Go to **`Views/Product/Index.cshtml`**  
2. Add the following code:  

```html
@model IEnumerable<MyMvcApp.Models.Product>

<h2>Product List</h2>

<table>
    <tr>
        <th>Name</th>
        <th>Price</th>
        <th>Category</th>
        <th>Actions</th>
    </tr>

    @foreach (var item in Model)
    {
        <tr>
            <td>@item.Name</td>
            <td>@item.Price</td>
            <td>@item.Category</td>
            <td>
                @Html.ActionLink("Edit", "Edit", new { id = item.Id }) |
                @Html.ActionLink("Delete", "Delete", new { id = item.Id })
            </td>
        </tr>
    }
</table>

<p>@Html.ActionLink("Add New Product", "Create")</p>
```

🎉 **Now, it displays all products!**  

---

# **9️⃣ Adding New Products**
### **📌 Step 8: Create a Form for Adding Products**
1. Go to **`Views/Product/Create.cshtml`**  
2. Add the following code:  

```html
@model MyMvcApp.Models.Product

<h2>Add New Product</h2>

@using (Html.BeginForm())
{
    <label>Name:</label>
    @Html.TextBoxFor(m => m.Name)
    @Html.ValidationMessageFor(m => m.Name)

    <label>Price:</label>
    @Html.TextBoxFor(m => m.Price)
    @Html.ValidationMessageFor(m => m.Price)

    <label>Category:</label>
    @Html.TextBoxFor(m => m.Category)
    @Html.ValidationMessageFor(m => m.Category)

    <button type="submit">Save</button>
}
```

🚀 **Now, users can add products!**  

---

# **🔟 Updating & Deleting**
### **📌 Step 9: Implement Edit & Delete**
#### **Edit Product**
```csharp
public ActionResult Edit(int id)
{
    using (var db = new ApplicationDbContext())
    {
        var product = db.Products.Find(id);
        return View(product);
    }
}

[HttpPost]
public ActionResult Edit(Product product)
{
    using (var db = new ApplicationDbContext())
    {
        db.Entry(product).State = EntityState.Modified;
        db.SaveChanges();
        return RedirectToAction("Index");
    }
}
```

#### **Delete Product**
```csharp
public ActionResult Delete(int id)
{
    using (var db = new ApplicationDbContext())
    {
        var product = db.Products.Find(id);
        db.Products.Remove(product);
        db.SaveChanges();
        return RedirectToAction("Index");
    }
}
```

🎯 **Now users can update and delete products!**  

---

# **🎉 Conclusion**
✅ **Created a full CRUD system using ASP.NET MVC**  
✅ **Connected to a database using Entity Framework**  
✅ **Implemented validation and forms**  
✅ **Created views for managing data**  

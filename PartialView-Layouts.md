# **📌 1. What Are Partial Views?**
A **Partial View** is a **reusable HTML fragment** in ASP.NET MVC.  
- It **prevents code duplication** by allowing you to reuse UI elements.  
- It is **not a complete page** but a **piece of a page** (e.g., a navbar, footer, or product list).  
- Stored in the **`Views/Shared/` folder** or inside specific controller view folders.  

📌 **Partial Views vs. Layouts**  
| Feature        | Partial View          | Layout               |
|---------------|----------------------|----------------------|
| Purpose       | Reusable UI components | Overall page structure |
| Location      | `Views/Shared/` or specific views folder | `Views/Shared/` |
| Render Method | `@Html.Partial()` / `@Html.RenderPartial()` | `@RenderBody()` / `@RenderSection()` |

---

# **📌 2. Creating a Partial View**
✅ **Step 1: Create a Partial View**
- Right-click the **`Views/Shared/`** folder → **Add New Item** → **MVC View Page (Razor)**  
- Name it **`_ProductCard.cshtml`** (underscore `_` indicates a Partial View).  

✅ **Step 2: Add Code to `_ProductCard.cshtml`**
```html
@model MyMvcApp.Models.Product

<div class="product-card">
    <h2>@Model.Name</h2>
    <p>Price: $@Model.Price</p>
    <p>Category: @Model.Category</p>
</div>
```

---

# **📌 3. Using Partial Views in a View**
✅ **Modify `List.cshtml` to Use `_ProductCard.cshtml`**
```html
@model List<MyMvcApp.Models.Product>

<h1>Product List</h1>

@foreach (var item in Model)
{
    @Html.Partial("_ProductCard", item)
}
```
🎉 Now, `_ProductCard.cshtml` is **reused** for every product!  

---

# **📌 4. Passing Data to a Partial View**
✅ **Method 1: Using `@Html.Partial()`**  
```html
@Html.Partial("_ProductCard", product)
```
- **This renders the Partial View but does NOT share `ViewData` or `ViewBag`.**  

✅ **Method 2: Using `@Html.RenderPartial()`**  
```html
@{ Html.RenderPartial("_ProductCard", product); }
```
- **Same as `@Html.Partial()`, but renders directly (better for performance).**  

✅ **Method 3: Using `@Html.RenderAction()` (For Calling a Controller Action)**  
```html
@{ Html.RenderAction("GetProduct", "Product"); }
```
- **Calls a Controller Action that returns a Partial View.**  

---

# **📌 5. Using Partial Views with Layouts**
Partial Views can be **used inside Layouts** for **consistent headers, footers, and sidebars**.  

✅ **Modify `_Layout.cshtml` to Include a Partial View**
```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
</head>
<body>
    @Html.Partial("_Header")

    <div>
        @RenderBody()
    </div>

    @Html.Partial("_Footer")
</body>
</html>
```

✅ **Create `_Header.cshtml` Partial View**
```html
<header>
    <h1>My Website</h1>
    <nav>
        <a href="/">Home</a> |
        <a href="/Product/List">Products</a> |
        <a href="/Contact">Contact</a>
    </nav>
</header>
```

✅ **Create `_Footer.cshtml` Partial View**
```html
<footer>
    <p>© 2025 My Website</p>
</footer>
```

🎉 **Now, `_Header.cshtml` and `_Footer.cshtml` will be included on every page!**  

---

# **📌 6. Loading Partial Views with AJAX**
Partial Views can be **loaded dynamically using AJAX** to improve performance.  

✅ **Step 1: Create a Controller Action (`ProductController.cs`)**
```csharp
public ActionResult GetProduct(int id)
{
    var product = new Product { Name = "Laptop", Price = 1000, Category = "Electronics" };
    return PartialView("_ProductCard", product);
}
```

✅ **Step 2: Add JavaScript to Load the Partial View Dynamically**
```html
<div id="product-container"></div>

<script>
    $(document).ready(function () {
        $("#product-container").load("/Product/GetProduct?id=1");
    });
</script>
```
🎉 **Now, `_ProductCard.cshtml` is loaded dynamically!**  

---

# **🎯 Summary**
✅ **Partial Views** → Reusable UI components  
✅ **Usage** → Use `@Html.Partial()`, `@Html.RenderPartial()`, or `@Html.RenderAction()`  
✅ **Layouts** → Partial Views can be included inside Layouts  
✅ **AJAX** → Load Partial Views dynamically for performance  

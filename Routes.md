# **🚀 Routing in ASP.NET MVC**  


## **📌 What is Routing?**  
🚦 **Routing** in ASP.NET MVC is like a GPS 📍 for your web application. It helps the browser find the correct **controller and action method** when you type a URL.

💡 Imagine a postman delivering letters:  
- **Address (URL)** = Where to send the request.  
- **Postman (Router)** = Finds the correct house (Controller).  
- **Recipient (Action Method)** = Reads the letter (Handles the request).  

### **Example:**  
When you visit this URL:  
```
http://localhost/Home/Index
```
🔹 The MVC router will:  
1️⃣ Look for **HomeController** 🏠  
2️⃣ Inside HomeController, look for **Index() method** 📄  
3️⃣ Run `Index()` and return the page. ✅  

---

## **📌 Default Routing in MVC**  
When you create an ASP.NET MVC project, it already has **default routes** set up.  

🔹 **Go to `RouteConfig.cs` (inside `App_Start` folder)**  

```csharp
public class RouteConfig
{
    public static void RegisterRoutes(RouteCollection routes)
    {
        routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

        routes.MapRoute(
            name: "Default",
            url: "{controller}/{action}/{id}",
            defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
        );
    }
}
```

👀 **Breaking it down:**  
| Parameter        | Description |
|-----------------|-------------|
| `{controller}`  | Name of the controller. |
| `{action}`      | Name of the action method. |
| `{id}`          | Optional parameter (used for passing data). |

✅ If no controller or action is provided, it **defaults to**:  
```
Controller: Home  
Action: Index
```
So visiting `http://localhost/` is the same as `http://localhost/Home/Index`.

---

## **🎯 How Routing Works**  
If a user visits **http://localhost/Products/Details/5**  

🔹 MVC will search for:  
```csharp
public class ProductsController : Controller
{
    public ActionResult Details(int id)
    {
        return Content("Product ID: " + id);
    }
}
```
✅ Output:  
```
Product ID: 5
```

---

## **🛠 Creating a Custom Route**  
You can create your **own custom URL pattern**.  

🔹 Example:  
Instead of **http://localhost/Products/Details/5**  
We want **http://localhost/view-product/5**  

📌 **Modify `RouteConfig.cs`:**  
```csharp
routes.MapRoute(
    name: "CustomRoute",
    url: "view-product/{id}",
    defaults: new { controller = "Products", action = "Details", id = UrlParameter.Optional }
);
```

Now, visiting `http://localhost/view-product/5` will go to:  
```csharp
public class ProductsController : Controller
{
    public ActionResult Details(int id)
    {
        return Content("Product ID: " + id);
    }
}
```

✅ Output:  
```
Product ID: 5
```

---

## **📌 Route Parameters (Passing Data in URL)**  
You can pass **multiple parameters** in a URL.

🔹 Example:  
```
http://localhost/Orders/Details/123/Confirmed
```

📌 **Modify `RouteConfig.cs`:**  
```csharp
routes.MapRoute(
    name: "OrderRoute",
    url: "Orders/Details/{orderId}/{status}",
    defaults: new { controller = "Orders", action = "Details" }
);
```

📌 **Create `OrdersController.cs`:**  
```csharp
public class OrdersController : Controller
{
    public ActionResult Details(int orderId, string status)
    {
        return Content($"Order ID: {orderId}, Status: {status}");
    }
}
```

✅ Visiting `http://localhost/Orders/Details/123/Confirmed`  
**Output:**  
```
Order ID: 123, Status: Confirmed
```

---

## **📌 Attribute Routing (Another Way to Define Routes)**  
Instead of using `RouteConfig.cs`, you can **define routes directly in controllers**.  

🔹 **Enable Attribute Routing** in `RouteConfig.cs`:  
```csharp
routes.MapMvcAttributeRoutes();
```

🔹 **Define Route in Controller:**  
```csharp
public class BlogController : Controller
{
    [Route("blog/{postId}")]
    public ActionResult Read(int postId)
    {
        return Content("Blog Post ID: " + postId);
    }
}
```
✅ Visiting `http://localhost/blog/25`  
**Output:**  
```
Blog Post ID: 25
```

---

## **📌 Redirecting with Routes**  
You can **redirect users** from one page to another using routing.  

🔹 **Example: Redirect from Home to About page**  
```csharp
public ActionResult GoToAbout()
{
    return RedirectToRoute("Default", new { controller = "Home", action = "About" });
}
```
✅ Visiting `http://localhost/Home/GoToAbout` will redirect to `About()`.

---

## **🚀 Summary**  
✅ **Routing helps MVC find the correct controller & action.**  
✅ Default route is **`{controller}/{action}/{id}`**.  
✅ You can create **custom routes** for clean URLs.  
✅ **Attribute Routing** allows defining routes in controllers.  
✅ You can **pass parameters** in URLs.  

---

```c#
   public class RouteConfig
    {
        public static void RegisterRoutes(RouteCollection routes)
        {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            //Attribute Route  this one is recommented
            routes.MapMvcAttributeRoutes();

            //Custom Route
            routes.MapRoute(
               "RouteName",
               "project/released/{year}/{month}",
               new { controller = "Project", action = "ByReleaseDate" },
               new { year = @"\d{4},  month = @"\d{2}"}
            );
            //
            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
            );
        }
    }
```
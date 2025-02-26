# **📌 Error Handling in ASP.NET MVC**


## **📌 Why is Error Handling Important?**

Error handling allows you to:
1. **Provide meaningful feedback**: Let users know what went wrong in a way that is helpful and easy to understand.
2. **Avoid application crashes**: If errors occur, your application should continue running smoothly.
3. **Log errors**: You can log errors to track problems and improve your app.
4. **Prevent data loss**: If an error occurs while processing data, error handling can prevent the loss of important information.

Without proper error handling, your application may display unhelpful error messages like “500 Internal Server Error” or crash entirely, leaving users frustrated.

---

## **📌 Types of Errors in ASP.NET MVC**

There are two main types of errors in ASP.NET MVC:

1. **Handled Errors**: Errors that you anticipate and handle in your code, such as validation errors, database errors, or user input errors.
2. **Unhandled Errors**: Errors that occur unexpectedly during the execution of your application, such as a missing file, a network failure, or a coding mistake.

---

## **📌 Handling Errors in ASP.NET MVC**

ASP.NET MVC provides multiple ways to handle errors, including:

1. **Try-Catch Block**: For handling specific errors that you know might occur.
2. **Global Error Handling**: For handling unhandled errors that occur throughout the entire application.
3. **Custom Error Pages**: For displaying a user-friendly error page when something goes wrong.

Let's explore each method in more detail.

---

## **📌 1. Using Try-Catch Blocks for Handling Specific Errors**

A **try-catch** block is used to catch and handle specific exceptions that might occur during the execution of your code. You place the code that might cause an error inside the `try` block, and if an error occurs, it is caught in the `catch` block.

### **Example: Handling Database Errors**

Here’s an example of how to use a `try-catch` block to handle errors when working with a database:

```csharp
public ActionResult GetProduct(int productId)
{
    try
    {
        var product = db.Products.Find(productId);
        if (product == null)
        {
            throw new Exception("Product not found!");
        }
        
        return View(product);
    }
    catch (Exception ex)
    {
        // Log the error (you can log the error to a file, a database, etc.)
        Console.WriteLine(ex.Message);

        // Show a user-friendly error message
        ViewBag.ErrorMessage = "Something went wrong while fetching the product.";
        return View("Error");
    }
}
```

In this example:
- The code inside the **`try`** block attempts to fetch a product from the database.
- If an error occurs (for example, if the product ID doesn’t exist), the **`catch`** block will handle the error.
- The error message is logged, and a user-friendly error message is displayed on an **Error** view.

---

## **📌 2. Global Error Handling in ASP.NET MVC**

ASP.NET MVC also allows you to handle **global errors** that occur anywhere in your application. This ensures that even if an error is not caught by a try-catch block, the application won’t crash, and you can provide feedback to the user.

Global error handling is typically configured in the **`Global.asax`** file. You can use the **`Application_Error`** method to handle unhandled exceptions globally.

### **Step 1: Configure Global Error Handling in Global.asax**

Open the **`Global.asax`** file and add the following code to the **`Application_Error`** method:

```csharp
protected void Application_Error()
{
    Exception exception = Server.GetLastError();
    
    // Log the error
    // LogError(exception);  // Optionally, log the error to a file, database, or logging system
    
    // Clear the error from the server
    Server.ClearError();
    
    // Redirect to a custom error page
    Response.Redirect("~/Home/Error");
}
```

This code:
- Retrieves the last unhandled exception using **`Server.GetLastError()`**.
- Logs the error (you can log the error to a file, database, or use a logging service).
- Clears the error from the server to prevent the default error page from displaying.
- Redirects the user to a custom **Error** view, where you can display a user-friendly error message.

---

## **📌 3. Custom Error Pages**

To improve the user experience, it’s a good practice to display a custom error page when an error occurs. You can customize the error page to match the look and feel of your site and provide users with helpful information.

### **Step 1: Configure Custom Error Pages in Web.config**

In your **`Web.config`** file, you can configure custom error pages by modifying the **`<system.web>`** section:

```xml
<configuration>
  <system.web>
    <customErrors mode="On" defaultRedirect="~/Home/Error">
      <error statusCode="404" redirect="~/Home/NotFound" />
      <error statusCode="500" redirect="~/Home/Error" />
    </customErrors>
  </system.web>
</configuration>
```

In this example:
- **`mode="On"`** ensures that custom error pages are always shown.
- **`defaultRedirect`** specifies the default error page that users will be redirected to if an error occurs.
- You can also define specific error pages for different HTTP status codes. For example, a **404 Not Found** page and a **500 Internal Server Error** page.

---

### **Step 2: Create the Error View**

Now, create the **Error** and **NotFound** views in the **HomeController** to display user-friendly messages:

```csharp
public class HomeController : Controller
{
    public ActionResult Error()
    {
        ViewBag.ErrorMessage = "Oops! Something went wrong. Please try again later.";
        return View();
    }

    public ActionResult NotFound()
    {
        ViewBag.ErrorMessage = "The page you are looking for could not be found.";
        return View();
    }
}
```

In these actions, we display a message in the **ViewBag** that will be shown on the error page. The **Error** and **NotFound** views can be designed to display the error message in a user-friendly way.

---

## **📌 4. Logging Errors**

Logging errors is crucial for debugging and tracking issues in your application. It helps you keep a record of what went wrong, which is especially useful for developers when investigating problems.

You can use libraries such as **NLog**, **log4net**, or **Serilog** to log errors. Here’s an example using **NLog**:

### **Step 1: Install NLog via NuGet**

Open **NuGet Package Manager** and search for **NLog**, then install it.

### **Step 2: Configure NLog in Global.asax**

After installing NLog, you can configure it in the **`Global.asax`** file to log errors:

```csharp
protected void Application_Error()
{
    Exception exception = Server.GetLastError();
    
    // Log the error using NLog
    var logger = NLog.LogManager.GetCurrentClassLogger();
    logger.Error(exception, "Unhandled exception occurred");

    // Clear the error from the server
    Server.ClearError();
    
    // Redirect to the error page
    Response.Redirect("~/Home/Error");
}
```

In this example, we use **NLog** to log the exception whenever an error occurs.

---

## **📌 Summary**

- **Try-catch blocks** are used for handling specific errors in your code, allowing you to display meaningful error messages to users.
- **Global error handling** allows you to catch unhandled exceptions and prevent the application from crashing. It also lets you redirect users to a custom error page.
- **Custom error pages** make your application look more professional and provide users with a better experience during errors.
- **Logging** is essential for tracking errors and debugging your application, and you can use libraries like **NLog** or **log4net** to log errors effectively.

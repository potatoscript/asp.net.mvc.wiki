# **📌 Using Filters in ASP.NET MVC**

Filters in ASP.NET MVC are a powerful feature that allows you to run certain logic before or after specific actions are executed. You can use filters for tasks like authentication, authorization, logging, error handling, or modifying the result of an action. Filters provide a way to reuse code across multiple actions and controllers.

In this tutorial, we will explore the different types of filters in ASP.NET MVC, how to create and use them, and provide examples that are simple and easy to understand.

---

## **📌 Types of Filters in ASP.NET MVC**

ASP.NET MVC provides several types of filters that you can use to handle different scenarios. Here are the main types:

1. **Authorization Filters**  
   These filters are used to check whether a user is authorized to perform an action. An example is the `[Authorize]` attribute, which restricts access to certain actions or controllers based on the user's authentication status.

2. **Action Filters**  
   Action filters are used to execute code before and after an action method runs. You can use them to log details of the action, modify the input parameters, or change the result before returning it to the user.

3. **Result Filters**  
   Result filters are executed before and after an action result is executed (e.g., before rendering a view). You can use them to modify the response sent to the client, such as adding headers or performing logging.

4. **Exception Filters**  
   Exception filters handle any errors or exceptions that occur during the execution of an action. They are useful for global error handling or for providing user-friendly error messages when things go wrong.

5. **Global Filters**  
   These are filters that apply globally to all actions and controllers in your application. You can configure global filters in the `FilterConfig.cs` file.

Each type of filter has its own purpose, and understanding how to use them effectively can help you build better, cleaner, and more maintainable applications.

---

## **📌 Using Action Filters**

### **1. Pre-Action Logic with Action Filters**

You can use action filters to run code before an action method is executed. For example, you might want to check if a user is logged in before they can access a specific page.

#### **Step 1: Creating a Custom Action Filter**

To create a custom action filter, you need to inherit from `ActionFilterAttribute` and override the `OnActionExecuting` method. This method is called before an action method is executed.

Here’s an example of a custom action filter that checks if a user is authenticated:

```csharp
using System.Web.Mvc;

public class CheckLoginFilter : ActionFilterAttribute
{
    public override void OnActionExecuting(ActionExecutingContext filterContext)
    {
        // Check if the user is authenticated
        if (!filterContext.HttpContext.User.Identity.IsAuthenticated)
        {
            // Redirect to login page if not authenticated
            filterContext.Result = new RedirectResult("~/Account/Login");
        }

        // Continue with the action
        base.OnActionExecuting(filterContext);
    }
}
```

- **`OnActionExecuting`**: This method runs before the action is executed. It checks if the user is authenticated. If not, the user is redirected to the login page.
- **`filterContext.Result`**: This is used to change the result of the action (in this case, redirecting the user).

#### **Step 2: Using the Custom Action Filter**

You can apply the custom action filter to any controller or action by using the `[CheckLoginFilter]` attribute.

```csharp
public class HomeController : Controller
{
    [CheckLoginFilter]
    public ActionResult Dashboard()
    {
        return View();
    }
}
```

In this example, the **`Dashboard`** action will only be executed if the user is authenticated. If not, the user will be redirected to the login page.

---

## **📌 Using Result Filters**

Result filters allow you to modify the action result before it’s sent to the client. This is useful for cases where you need to add custom headers, log the result, or modify the view before rendering it.

#### **Step 1: Creating a Custom Result Filter**

Here’s an example of a result filter that logs the time it took to render a page:

```csharp
using System;
using System.Web.Mvc;

public class ExecutionTimeFilter : ResultFilterAttribute
{
    public override void OnResultExecuted(ResultExecutedContext filterContext)
    {
        var timeTaken = DateTime.Now - filterContext.HttpContext.Items["StartTime"] as DateTime?;
        Console.WriteLine("Action executed in: " + timeTaken);
        base.OnResultExecuted(filterContext);
    }

    public override void OnResultExecuting(ResultExecutingContext filterContext)
    {
        filterContext.HttpContext.Items["StartTime"] = DateTime.Now;
        base.OnResultExecuting(filterContext);
    }
}
```

- **`OnResultExecuting`**: This method runs before the result is executed, and it stores the start time in the **`HttpContext.Items`** collection.
- **`OnResultExecuted`**: This method runs after the result is executed and logs the time taken to render the page.

#### **Step 2: Using the Custom Result Filter**

You can use the custom result filter on an action or a controller by applying the `[ExecutionTimeFilter]` attribute:

```csharp
public class HomeController : Controller
{
    [ExecutionTimeFilter]
    public ActionResult About()
    {
        return View();
    }
}
```

Now, the time taken to execute the **`About`** action will be logged every time the page is requested.

---

## **📌 Using Exception Filters**

Exception filters handle errors that occur during the execution of an action method. You can use them to log errors, show user-friendly messages, or redirect users to a custom error page.

#### **Step 1: Creating a Custom Exception Filter**

Here’s an example of an exception filter that logs the exception and redirects the user to a custom error page:

```csharp
using System.Web.Mvc;

public class CustomExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext filterContext)
    {
        // Log the exception (for this example, we're just writing it to the console)
        Console.WriteLine(filterContext.Exception.Message);

        // Set the result to redirect to a custom error page
        filterContext.Result = new RedirectResult("~/Home/Error");

        // Mark the exception as handled so it doesn't propagate further
        filterContext.ExceptionHandled = true;
    }
}
```

- **`OnException`**: This method is called when an exception is thrown. It logs the exception and sets the result to redirect to a custom error page.

#### **Step 2: Using the Custom Exception Filter**

You can apply the exception filter globally or to specific actions.

- **Globally**: Add it in the `FilterConfig.cs` file.

```csharp
public static void RegisterGlobalFilters(GlobalFilterCollection filters)
{
    filters.Add(new CustomExceptionFilter());
}
```

- **Per Action**: Apply it to an action or controller.

```csharp
[CustomExceptionFilter]
public ActionResult Index()
{
    throw new Exception("Something went wrong!");
}
```

In this example, if an exception occurs in the **`Index`** action, the user will be redirected to the **`Error`** action in the **`HomeController`**.

---

## **📌 Using Authorization Filters**

Authorization filters are used to check if the user has the appropriate permissions to access a specific action. You can use built-in filters like `[Authorize]` or create your own custom authorization filters.

#### **Step 1: Using the Built-in [Authorize] Attribute**

To restrict access to an action or controller, you can apply the `[Authorize]` attribute. For example, to allow only authenticated users to access a controller, you can use:

```csharp
[Authorize]
public class AccountController : Controller
{
    public ActionResult Profile()
    {
        return View();
    }
}
```

This ensures that only authenticated users can access the **`Profile`** action.

---

## **📌 Global Filters**

Sometimes you want to apply filters to all actions across your application. You can add them globally in the **`FilterConfig.cs`** file.

#### **Step 1: Adding Global Filters**

In the **`FilterConfig.cs`** file, you can register filters that will apply to every action:

```csharp
public static void RegisterGlobalFilters(GlobalFilterCollection filters)
{
    filters.Add(new HandleErrorAttribute()); // Handles errors globally
    filters.Add(new AuthorizeAttribute());  // Ensures authentication globally
}
```

---

## **📌 Summary**

- **Action Filters** allow you to run logic before or after an action method is executed.
- **Result Filters** allow you to modify the response before it’s sent to the client.
- **Exception Filters** help you handle errors and exceptions globally.
- **Authorization Filters** are used to enforce security and user access.
- **Global Filters** apply filters across all actions in the application.

# **📌 Authentication and Authorization in ASP.NET MVC**

Authentication and Authorization are essential concepts in any web application to ensure that only authorized users can access specific resources.

- **Authentication** is the process of verifying who the user is (logging in).
- **Authorization** determines what an authenticated user is allowed to do (permissions).

In this section, we will explore how to implement both authentication and authorization in your ASP.NET MVC application.

---

## **📌 Authentication in ASP.NET MVC**

Authentication ensures that only verified users can access your application or certain parts of it. ASP.NET MVC provides several ways to authenticate users, such as using Forms Authentication, Windows Authentication, and more.

For this tutorial, we will focus on **Forms Authentication**.

### **1. Setting Up Forms Authentication in ASP.NET MVC**

To implement **Forms Authentication**, you need to configure it in the **`web.config`** file and implement login logic in your application.

#### **Step 1: Configure Authentication in web.config**

In your **`web.config`** file, add the following configuration to enable Forms Authentication:

```xml
<configuration>
  <system.web>
    <authentication mode="Forms">
      <forms loginUrl="~/Account/Login" timeout="30" />
    </authentication>
  </system.web>
</configuration>
```

- **`loginUrl="~/Account/Login"`**: Specifies the URL for the login page, which will be used when a user is not authenticated.
- **`timeout="30"`**: Sets the timeout for the authentication ticket (in minutes).

#### **Step 2: Create the Login Controller and Action**

Now, you need to create a controller with a login action that will handle user login.

In **`AccountController.cs`**, create the login action:

```csharp
public class AccountController : Controller
{
    // GET: Login Page
    public ActionResult Login()
    {
        return View();
    }

    // POST: Authenticate user and log in
    [HttpPost]
    public ActionResult Login(string username, string password)
    {
        // Validate username and password (this is just a simple example)
        if (username == "admin" && password == "password123")
        {
            // Create the authentication ticket
            FormsAuthentication.SetAuthCookie(username, false);

            // Redirect to the homepage after successful login
            return RedirectToAction("Index", "Home");
        }

        // If login fails, show an error message
        ViewBag.ErrorMessage = "Invalid login attempt.";
        return View();
    }
}
```

- **`FormsAuthentication.SetAuthCookie(username, false)`**: This method sets a cookie to authenticate the user and allows them to access the application.
- If the user is successfully authenticated, they are redirected to the **`Home/Index`** page.

#### **Step 3: Create the Login View**

Create the **`Login.cshtml`** view inside the **`Views/Account/`** folder:

```html
@{
    ViewBag.Title = "Login";
}

<h2>Login</h2>

<form method="post">
    <div>
        <label for="username">Username:</label>
        <input type="text" name="username" id="username" required />
    </div>
    <div>
        <label for="password">Password:</label>
        <input type="password" name="password" id="password" required />
    </div>
    <div>
        <button type="submit">Login</button>
    </div>

    @if (ViewBag.ErrorMessage != null)
    {
        <div style="color:red;">
            @ViewBag.ErrorMessage
        </div>
    }
</form>
```

- This form will submit the **username** and **password** to the **`Login`** action.
- If the login fails, an error message is displayed.

---

## **📌 Authorization in ASP.NET MVC**

Authorization is the process of granting or denying users access to specific resources based on their roles or permissions. After a user is authenticated, you can restrict their access to certain parts of your application.

### **2. Role-Based Authorization**

In role-based authorization, users are assigned roles, and access is granted or denied based on the user’s role. ASP.NET MVC allows you to specify roles and restrict access to specific actions or controllers.

#### **Step 1: Assigning Roles to Users**

In a real-world application, users are often stored in a database along with their roles. However, for simplicity, let’s hard-code roles in this example.

In **`AccountController.cs`**, modify the login logic to check the role of the user:

```csharp
[HttpPost]
public ActionResult Login(string username, string password)
{
    if (username == "admin" && password == "password123")
    {
        // Assign role to the user
        var role = "Admin";  // Hardcoding the role for simplicity
        FormsAuthentication.SetAuthCookie(username, false);

        // Store the role in a session or use role-based authorization
        Session["UserRole"] = role;

        return RedirectToAction("Index", "Home");
    }

    ViewBag.ErrorMessage = "Invalid login attempt.";
    return View();
}
```

#### **Step 2: Restricting Access Based on Role**

You can restrict access to certain controllers or actions based on the user's role using the **`[Authorize]`** attribute.

For example, to restrict access to the **`Admin`** controller action to users with the role "Admin", you can use the following code in **`HomeController.cs`**:

```csharp
[Authorize(Roles = "Admin")]
public ActionResult AdminDashboard()
{
    return View();
}
```

- **`[Authorize(Roles = "Admin")]`** ensures that only users with the "Admin" role can access this action.
- If a non-Admin user tries to access this action, they will be redirected to the login page.

#### **Step 3: Protecting Multiple Actions**

You can also protect multiple actions in the same controller by adding the `[Authorize]` attribute at the controller level.

```csharp
[Authorize(Roles = "Admin")]
public class AdminController : Controller
{
    public ActionResult Dashboard()
    {
        return View();
    }

    public ActionResult ManageUsers()
    {
        return View();
    }
}
```

- This will ensure that all actions in the **`AdminController`** require the "Admin" role.

---

## **📌 Redirecting Unauthorized Users**

When an unauthorized user tries to access a restricted resource, you might want to redirect them to a specific page, such as a login page or a page explaining why they are not authorized.

You can modify the **`web.config`** file to configure this:

```xml
<configuration>
  <system.web>
    <authorization>
      <deny users="?" /> <!-- Deny anonymous users -->
      <allow users="admin" /> <!-- Allow admin users -->
    </authorization>
  </system.web>
</configuration>
```

Alternatively, you can use **`[Authorize]`** with a custom redirect:

```csharp
[Authorize]
public ActionResult Profile()
{
    if (Session["UserRole"] != "Admin")
    {
        return RedirectToAction("Unauthorized", "Home");
    }

    return View();
}
```

This will redirect users who don’t have the correct role to a custom **`Unauthorized`** page.

---

## **📌 Log Out and Clear Authentication**

To log the user out and clear the authentication cookie, you can use the **`FormsAuthentication.SignOut()`** method.

Here’s how you can log the user out in the **`AccountController.cs`**:

```csharp
public ActionResult LogOff()
{
    // Sign out and redirect to the homepage
    FormsAuthentication.SignOut();
    return RedirectToAction("Index", "Home");
}
```

This will clear the authentication cookie and redirect the user to the **`Index`** action in the **`HomeController`**.

---

## **📌 Summary**

- **Authentication** verifies who the user is (e.g., through a login form).
- **Authorization** determines what the user can do or which resources they can access based on their role.
- **Forms Authentication** is commonly used to authenticate users, and **Roles** can be assigned to users for authorization purposes.
- Use the **`[Authorize]`** attribute to protect actions and controllers from unauthorized access.

By setting up **Authentication** and **Authorization** properly, you ensure that only authorized users can access your application and its resources. This is a key part of securing your application.


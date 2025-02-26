# **📌 Data Validation and Annotations in ASP.NET MVC**  

## **🚀 What is Data Validation?**  
Data validation ensures that **user input is correct** before saving it to the database.  

✅ **Why is it important?**  
- Prevents users from entering **invalid or harmful data**.  
- Helps **avoid errors** and **improves security**.  
- Provides **useful feedback** to users when they enter incorrect information.  

---

# **1️⃣ How Validation Works in ASP.NET MVC**
ASP.NET MVC uses **Data Annotations** to validate models.  

🔹 **Example:** If we have a form that collects **username and age**, we can add rules like:  
- The username **must not be empty**.  
- The age **must be a number** and **greater than 18**.  

---

# **2️⃣ Setting Up a Model with Data Annotations**
A **model** represents the data in an ASP.NET MVC application.  

### **📌 Step 1: Create a Model**
Go to your **Models** folder and create a new **C# class** called `User.cs`:  

```csharp
using System;
using System.ComponentModel.DataAnnotations; // Required for validation

namespace MyMvcApp.Models
{
    public class User
    {
        [Required(ErrorMessage = "Username is required.")]
        public string Username { get; set; }

        [Range(18, 100, ErrorMessage = "Age must be between 18 and 100.")]
        public int Age { get; set; }

        [EmailAddress(ErrorMessage = "Invalid email format.")]
        public string Email { get; set; }

        [RegularExpression(@"^[0-9]{10}$", ErrorMessage = "Phone number must be 10 digits.")]
        public string PhoneNumber { get; set; }
    }
}
```
✅ **What does this do?**  
- `[Required]` → **Username must not be empty.**  
- `[Range(18, 100)]` → **Age must be between 18 and 100.**  
- `[EmailAddress]` → **Email must be in a valid format (e.g., `user@example.com`).**  
- `[RegularExpression]` → **Phone number must be exactly 10 digits.**  

---

# **3️⃣ Creating a Form in a View**
Now, let’s create a **form** that allows users to enter their details.  

### **📌 Step 2: Create a View**
Go to **`Views/Home`**, create a new file **`Create.cshtml`**, and add the following:  

```html
@model MyMvcApp.Models.User

@{
    ViewBag.Title = "Create User";
}

<h2>Create User</h2>

@using (Html.BeginForm("Create", "Home", FormMethod.Post))
{
    <div>
        <label>Username:</label>
        @Html.TextBoxFor(m => m.Username)
        @Html.ValidationMessageFor(m => m.Username)
    </div>

    <div>
        <label>Age:</label>
        @Html.TextBoxFor(m => m.Age)
        @Html.ValidationMessageFor(m => m.Age)
    </div>

    <div>
        <label>Email:</label>
        @Html.TextBoxFor(m => m.Email)
        @Html.ValidationMessageFor(m => m.Email)
    </div>

    <div>
        <label>Phone Number:</label>
        @Html.TextBoxFor(m => m.PhoneNumber)
        @Html.ValidationMessageFor(m => m.PhoneNumber)
    </div>

    <button type="submit">Submit</button>
}
```

✅ **What does this do?**  
- Creates a form with fields for **Username, Age, Email, and Phone Number**.  
- Uses `@Html.TextBoxFor()` to create input fields.  
- Uses `@Html.ValidationMessageFor()` to **display error messages** when validation fails.  

---

# **4️⃣ Adding Validation Logic in the Controller**
Now, we need to **process the form data** and validate it in the controller.  

### **📌 Step 3: Modify the Controller**
Open **`Controllers/HomeController.cs`** and update it like this:  

```csharp
using System.Web.Mvc;
using MyMvcApp.Models;

namespace MyMvcApp.Controllers
{
    public class HomeController : Controller
    {
        [HttpGet]
        public ActionResult Create()
        {
            return View();
        }

        [HttpPost]
        public ActionResult Create(User user)
        {
            if (ModelState.IsValid)
            {
                return Content("User created successfully!");
            }
            return View(user);
        }
    }
}
```

✅ **What happens here?**  
- `HttpGet Create()` → **Shows the form.**  
- `HttpPost Create(User user)` →  
  - If `ModelState.IsValid` **(meaning validation passed), it saves the data.**  
  - Otherwise, **it shows errors** and asks the user to fix them.  

---

# **5️⃣ Enabling Client-Side Validation**
Right now, validation **only works when we submit the form** (server-side validation).  

To enable **instant validation (client-side)**, we need to **include jQuery validation scripts**.  

### **📌 Step 4: Add jQuery Validation**  
Open **`Views/Shared/_Layout.cshtml`** and add this at the bottom **before `</body>`**:  

```html
<script src="https://ajax.aspnetcdn.com/ajax/jquery/jquery-3.6.0.min.js"></script>
<script src="https://ajax.aspnetcdn.com/ajax/jquery.validate/1.19.3/jquery.validate.min.js"></script>
<script src="https://ajax.aspnetcdn.com/ajax/mvc/5.0/jquery.validate.unobtrusive.min.js"></script>
```

✅ **What does this do?**  
- Adds **jQuery** for client-side validation.  
- When a user types, errors will appear **instantly** instead of after submitting.  

---

# **6️⃣ Displaying Error Messages in a Stylish Way**
The default error messages **don’t look good**. Let’s improve them with **CSS**.  

### **📌 Step 5: Add Styling for Errors**
Modify **`_Layout.cshtml`** and add this inside `<head>`:  

```html
<style>
    .field-validation-error {
        color: red;
        font-weight: bold;
    }
    input.input-validation-error {
        border: 2px solid red;
    }
</style>
```

✅ **Now:**  
- Error messages will be **bold and red**.  
- Incorrect fields will have a **red border**.  

---

# **🎯 Final Test**
1️⃣ Run the project (`F5` in Visual Studio).  
2️⃣ Go to **`/Home/Create`** in your browser.  
3️⃣ Try submitting the form **with empty or invalid data**.  
4️⃣ You will see **instant error messages** and **validation working perfectly**.  
5️⃣ **Fix the errors** and submit again—if all fields are correct, it will say `"User created successfully!"`.  

---

# **📌 Summary**
✅ **Created a model with validation rules using `[Required]`, `[Range]`, `[EmailAddress]`, etc.**  
✅ **Built a form in a view using `@Html.TextBoxFor()` and `@Html.ValidationMessageFor()`.**  
✅ **Added validation logic in the controller (`ModelState.IsValid`).**  
✅ **Enabled client-side validation with jQuery.**  
✅ **Styled the error messages for better UX.**  


---

1. In the Model and the validation notation
```c#
[DisplayName("Project Title")] //data annotation with the tab helper
[Required(ErrorMessage = "You need to give Project Title")]
public string name { get; set; }
```
2. In the View set the validation
```cshtml
@Html.ValidationSummary(true, "", new { @class = "text-danger" })
<div class="col-8">
   <input asp-for="name" class="form-control" />
   <span asp-validation-for="name" class="text-danger"></span>
</div>
```
or
```cshtml
<div asp-validation-summary="ModelOnly" class="text-danger"></div>
```


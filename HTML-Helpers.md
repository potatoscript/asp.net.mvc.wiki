# **HTML Helpers in ASP.NET MVC**  


## **📌 What Are HTML Helpers?**  
HTML Helpers are **special C# methods** that help us **generate HTML code easily** in ASP.NET MVC.  

Think of it like this:  
🔴 **Without HTML Helpers** → We write **HTML code manually**.  
🟢 **With HTML Helpers** → We use **shortcuts (methods)** to **automatically create HTML elements**.  

**Example:**  
```html
<!-- Normal HTML -->
<input type="text" name="username" />

<!-- Using HTML Helper in ASP.NET MVC -->
@Html.TextBox("username")
```  
💡 **Both do the same thing!** But the second one is easier to write and maintain.  

---

## **🔧 Why Use HTML Helpers?**  
✅ **Saves time** – No need to write long HTML manually.  
✅ **Prevents errors** – No missing or broken tags.  
✅ **Works well with Models** – Helps link HTML forms to C# objects.  

---

## **🎯 Common HTML Helpers**  

### **1️⃣ `Html.TextBox()` – Create Text Input Fields**  
```html
@Html.TextBox("username")
```
🔹 This creates:  
```html
<input type="text" name="username" id="username">
```
👀 **You can also add attributes (like class, placeholder, etc.)**:  
```html
@Html.TextBox("username", "", new { @class = "form-control", placeholder = "Enter your name" })
```
🔹 This creates:  
```html
<input type="text" name="username" class="form-control" placeholder="Enter your name">
```

---

### **2️⃣ `Html.Password()` – Create Password Fields**  
```html
@Html.Password("password")
```
🔹 This creates:  
```html
<input type="password" name="password" id="password">
```

---

### **3️⃣ `Html.TextArea()` – Create Multi-line Text Fields**  
```html
@Html.TextArea("comments", "", new { rows = 5, cols = 40 })
```
🔹 This creates:  
```html
<textarea name="comments" rows="5" cols="40"></textarea>
```

---

### **4️⃣ `Html.CheckBox()` – Create Checkboxes**  
```html
@Html.CheckBox("agree")
```
🔹 This creates:  
```html
<input type="checkbox" name="agree" id="agree">
```
✅ **Checked by default?**  
```html
@Html.CheckBox("agree", true)
```
🔹 This creates:  
```html
<input type="checkbox" name="agree" id="agree" checked="checked">
```

---

### **5️⃣ `Html.RadioButton()` – Create Radio Buttons**  
```html
@Html.RadioButton("gender", "Male") Male
@Html.RadioButton("gender", "Female") Female
```
🔹 This creates:  
```html
<input type="radio" name="gender" value="Male"> Male
<input type="radio" name="gender" value="Female"> Female
```

---

### **6️⃣ `Html.DropDownList()` – Create Dropdown Lists**  
```html
@Html.DropDownList("country", new List<SelectListItem> {
    new SelectListItem { Text = "Japan", Value = "JP" },
    new SelectListItem { Text = "USA", Value = "US" },
    new SelectListItem { Text = "France", Value = "FR" }
})
```
🔹 This creates:  
```html
<select name="country">
    <option value="JP">Japan</option>
    <option value="US">USA</option>
    <option value="FR">France</option>
</select>
```

---

### **7️⃣ `Html.ListBox()` – Create Multi-Select List Boxes**  
```html
@Html.ListBox("fruits", new List<SelectListItem> {
    new SelectListItem { Text = "Apple", Value = "Apple" },
    new SelectListItem { Text = "Banana", Value = "Banana" },
    new SelectListItem { Text = "Cherry", Value = "Cherry" }
})
```
🔹 This creates:  
```html
<select name="fruits" multiple="multiple">
    <option value="Apple">Apple</option>
    <option value="Banana">Banana</option>
    <option value="Cherry">Cherry</option>
</select>
```

---

### **8️⃣ `Html.ActionLink()` – Create Links to MVC Actions**  
```html
@Html.ActionLink("Go to Home", "Index", "Home")
```
🔹 This creates:  
```html
<a href="/Home/Index">Go to Home</a>
```

---

### **9️⃣ `Html.BeginForm()` – Create Forms That Submit Data to Controllers**  
```html
@using (Html.BeginForm("Login", "Account", FormMethod.Post))
{
    @Html.TextBox("username")
    @Html.Password("password")
    <button type="submit">Login</button>
}
```
🔹 This creates:  
```html
<form action="/Account/Login" method="post">
    <input type="text" name="username">
    <input type="password" name="password">
    <button type="submit">Login</button>
</form>
```

---

## **🎯 Summary**  
✅ HTML Helpers **simplify HTML generation** in ASP.NET MVC.  
✅ They **save time and prevent errors**.  
✅ You can **add attributes** to customize elements.  
✅ They work **perfectly with MVC Models**.  


---

- used to modify HTML, it is more lightweight than web form controls.
- It is just a method that returns a string.
- You can create your own helpers or use the built in HTML helpers

|HTML Helpers | Razor Syntax | Output |
|------|----|-------|
|ActionLink()|@Html.ActionLink("Home Page", "Index", "HomeController")| `<a href="/Home/Index">Home Page</a>`|

- The first parameters is the link text, and the second parameters is the name of the controller action.
- You can pass value o a controller action
```cshtml
   @Html.ActionLink("Home page","About", new {Id=8})
```
- The above will give your the following output
```cshtml
   <a href="/Home/About/8">Home Page</a>
```
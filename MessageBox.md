# **🎯 Creating Custom Message Boxes in ASP.NET MVC**  

## **📌 What is a Message Box?**  
A **Message Box** is a small popup that gives users information, warnings, or choices. You can use it to:  
✅ **Show alerts** ("Data saved successfully!")  
✅ **Ask for confirmation** ("Are you sure you want to delete this?")  
✅ **Show errors** ("Something went wrong!")  

By default, **JavaScript has a built-in alert box**:  
```javascript
alert("Hello! This is a simple message.");
```
But that looks ugly and boring. 😴 We need a **custom-designed** message box that looks **modern, stylish, and professional**.  

---

## **📌 Types of Message Boxes**  
We will create **three types** of message boxes:  
1️⃣ **Simple Alert Box** – Just shows a message.  
2️⃣ **Confirmation Box** – Asks the user to confirm (Yes/No).  
3️⃣ **Fancy Modal Box** – A stylish pop-up with animations.  

---

# **PART 1️⃣: Creating a Simple Alert Box**  

### **Step 1: Add JavaScript for Alerts**  
Go to your **`Views/Shared/_Layout.cshtml`** (this is the main template of your app) and add this inside `<head>`:  

```html
<script>
    function showAlert(message) {
        alert(message); // Basic alert
    }
</script>
```
✅ **What does this do?**  
- `showAlert("Hello!")` will **pop up a message** to the user.  

---

### **Step 2: Call the Alert from a View**  
Now, go to any **view file** (`Views/Home/Index.cshtml`) and **add this button**:  

```html
<button onclick="showAlert('Welcome to our website!')">Click Me</button>
```
👆 **Clicking the button will show a popup** with the text **"Welcome to our website!"**  

---

# **PART 2️⃣: Creating a Confirmation Box (Yes/No Dialog)**  

Sometimes, we need to **ask users for confirmation** before doing an action (like deleting something).  

### **Step 1: Create the JavaScript Function**  
Modify the JavaScript in **`_Layout.cshtml`**:  

```html
<script>
    function showConfirm(message) {
        var result = confirm(message);
        if (result) {
            alert("You clicked OK!");
        } else {
            alert("You clicked Cancel!");
        }
    }
</script>
```

### **Step 2: Call It from a Button**  
Add this button in **`Index.cshtml`**:  

```html
<button onclick="showConfirm('Are you sure you want to proceed?')">Confirm Action</button>
```
✅ **What happens?**  
- A box appears asking **"Are you sure you want to proceed?"**  
- If you click **OK**, it will show **"You clicked OK!"**  
- If you click **Cancel**, it will show **"You clicked Cancel!"**  

🎉 **We now have a working confirmation box!**  

---

# **PART 3️⃣: Creating a Fancy Custom Message Box (Styled with CSS + JavaScript)**  

Now, let’s create a **super professional, fancy, animated message box** that looks like a real pop-up.  

### **Step 1: Add the HTML for the Message Box**  
Modify your **`Index.cshtml`** and add this **inside `<body>`**:  

```html
<!-- Hidden Message Box -->
<div id="customMessageBox" class="message-box">
    <div class="message-content">
        <p id="messageText">This is a message!</p>
        <button onclick="closeMessage()">OK</button>
    </div>
</div>
```

✅ **What is this?**  
- A **hidden div** (`#customMessageBox`) that acts like a pop-up  
- A **message text** (`#messageText`) that we will change dynamically  
- A **close button** to dismiss it  

---

### **Step 2: Add CSS to Style the Box**  
Add this **inside `<head>` in `_Layout.cshtml`**:  

```html
<style>
    .message-box {
        display: none; /* Hidden by default */
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        background: white;
        padding: 20px;
        border-radius: 10px;
        box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.2);
        text-align: center;
    }
    .message-box .message-content {
        padding: 10px;
    }
</style>
```

✅ **What does this do?**  
- Makes the message box **centered and styled**  
- **Hides the box by default** (`display: none;`)  

---

### **Step 3: Add JavaScript to Show/Hide the Box**  
Add this inside `<head>` in `_Layout.cshtml`:  

```html
<script>
    function showMessageBox(message) {
        document.getElementById("messageText").innerText = message;
        document.getElementById("customMessageBox").style.display = "block";
    }
    
    function closeMessage() {
        document.getElementById("customMessageBox").style.display = "none";
    }
</script>
```

✅ **How does this work?**  
- `showMessageBox("Hello!")` will **show the message box**  
- `closeMessage()` will **hide the message box**  

---

### **Step 4: Add a Button to Trigger the Message Box**  
Modify `Index.cshtml`:  

```html
<button onclick="showMessageBox('This is a fancy message!')">Show Custom Message</button>
```
✅ Now, clicking this button **shows the fancy message box!** 🎉  

---

# **PART 4️⃣: Making the Message Box More Advanced**  

### **Adding Different Message Types (Success, Error, Warning)**
Modify the **CSS** in `_Layout.cshtml`:

```html
<style>
    .success { background-color: #4CAF50; color: white; }
    .error { background-color: #F44336; color: white; }
    .warning { background-color: #FFC107; color: black; }
</style>
```

Modify **JavaScript** in `_Layout.cshtml`:

```html
function showMessageBox(message, type) {
    var box = document.getElementById("customMessageBox");
    box.className = "message-box " + type; // Change color
    document.getElementById("messageText").innerText = message;
    box.style.display = "block";
}
```

✅ Now, call it like this in **Index.cshtml**:  
```html
<button onclick="showMessageBox('Success!', 'success')">Success</button>
<button onclick="showMessageBox('Error!', 'error')">Error</button>
<button onclick="showMessageBox('Warning!', 'warning')">Warning</button>
```
🎉 **Now we have fully working custom message boxes!** 🚀  

---

## **📌 Summary**
✅ **Basic alert boxes with `alert()`**  
✅ **Confirmation boxes with `confirm()`**  
✅ **Custom pop-up with stylish CSS and JavaScript**  
✅ **Different message types (Success, Error, Warning)**  

---

### MessageBox

* [Alert](#Alert)
* [Confirm](#Confirm)

### Alert
- In the Controller
```c#
   try
   {
      TempData["testmsg"] = "Done";
      return RedirectToAction("Index");
   }
   catch (Exception e)
   {
      TempData["testmsg"] = e.Message;
   }
```
- In the View Index.cshtml
```cshtml
   @{
       ViewBag.Title = "Home Page";
   }

   @if(TempData["testmsg"]!= null)
   {
       <script>alert("@TempData["testmsg"]");</script>
   }
```

[home](#MessageBox)
### Confirm
- use ActionLink
  - ActionLink => <a></a>
  - ControllerName => Delete -> DeleteController => you need View file for it as well
  - DeleteAction => ActionResult Name in Controller
```cshtml
   @Html.ActionLink(
                     "Delete", 
                     "DeleteAction",
                     "ControllerName",
                     new { confirm = true, other_parameter = "deleteConfirm"},
                     new { onclick = "return confirm('Do you really want to delete this product ?')"}) 
```
- If user confirm, then link parameter will pass to the controller action method
```c#
   public ActionResult DeleteAction(bool confirm, string other_parameter)
   {
      // If user confirm to delete then this action will fire
      // and you can pass true value.
      
      return View();
   }
```


[home](#MessageBox)








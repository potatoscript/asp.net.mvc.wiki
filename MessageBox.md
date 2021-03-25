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








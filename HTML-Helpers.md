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
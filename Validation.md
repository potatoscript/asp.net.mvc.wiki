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


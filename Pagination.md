1. Create page button
```cshtml
@{
   if (Model.Task.Count > 0)
   {
      var n = ViewBag.totalPerPage; //number per page
      Double a = (double)Model.Task.Count / n;
      var totalpage = Math.Ceiling(a);
      if (totalpage < 1) totalpage = 1;
      var k = 1;
      for (var j = 0; j < totalpage; j++)
     {
        <th>
          <input type="button" onclick="loadHomePage('@ViewBag.StartDate','@ViewBag.EndDate',@k)" value="@k " class="btn btn-info" />
       </th>
       k++;
     }
   }
}
```
2. Filter the database
```cshtml
@if (Model.Task.Count > 0)
{
   var n = ViewBag.totalPerPage;
   var a = Int32.Parse(ViewBag.page)-1;
   var s = 0;
   if (a > 0) s = a*n;
   var t = Model.Task.Count;
   if (s+n < t) t = s+n;
   for (var j=s;j<t;j++)
   {
      //list table data
   }
}
```







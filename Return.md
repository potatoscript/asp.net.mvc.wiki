1. RedirectToAction
```c#
return RedirectToAction(
   "ReloadTable",
   Controllerx, 
   new { 
        StartDate = StartDate, 
        EndDate = EndDate
   });
```
2. LocalRedirect
```c#
   string returnUrl = Url.Content("~/");
   return LocalRedirect(returnUrl);
```
3. use the Javascript Ajax
```c#
jQuery('#table_process_list td')
        .click(function (event) {

            var CI = jQuery(this).parent().children().index(this);
            var RI = jQuery(this).parent().parent().children().index(this.parentNode);
            var table = document.getElementById("table_process_list");
            var docno = document.getElementById("doc_no").value;

           var url = _url + "Process?p_doc_no="+docno+"&p_id=" + table.rows[RI].cells[0].innerText;


            if (CI == 3) {
                var table = document.getElementById("table_process_list");

                jQuery.ajax({
                    type: "POST",
                    url: _url + 'Process/Delete',
                    data: jQuery.param({
                        Id: parseInt(table.rows[RI].cells[0].innerText),
                        confirm: true
                    }),
                    success: function (res) {
                        showPopup(url, 'Process Cost');
                    }
                });
            }else{
                showPopup(url, 'Process Cost');
            }
            
        })
```
- and your c# method in the controller must return void
```c#
public async void Delete(
            Process model,
            bool confirm,
            int Id
        )
        {
            if (Id == null || Id == 0)  //this is used for the validation as well but in the server side
            {
                //return NotFound();
            }
            else
            {
                if (ModelState.IsValid && confirm == true)
                {


                    HttpClient client = _api.Initial();

                    var content = new StringContent(JsonConvert.SerializeObject(model), Encoding.UTF8, "application/json");

                    var action = "api/process/delete-process-by-id/" + Id;

                    HttpResponseMessage res = await client.PostAsync(action, content).ConfigureAwait(false);


                    res.EnsureSuccessStatusCode();
                    if (res.IsSuccessStatusCode)
                    {

                        var result = res.Content.ReadAsStringAsync().Result;

                        //string returnUrl = Url.Content("~/");

                        //return LocalRedirect(returnUrl);
                        

                    }


                }
            }

            //return View();
        }
```


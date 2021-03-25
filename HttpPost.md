- After post (click submit button) will return to Index page : RedirectToAction("Index");
```c#
using ProjectManagement.Models;
namespace ProjectManagement.Controllers
{
    public class HomeController : Controller
    {

        public ActionResult New()
        {
            ViewBag.Message = "Create New Project";

            return View();
        }


        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult New(ProjectModel model)
        {
            if (ModelState.IsValid)
            {
                return RedirectToAction("Index");
            }
            return View();

        }

    }
}

```
```c#
   public class RouteConfig
    {
        public static void RegisterRoutes(RouteCollection routes)
        {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            //Attribute Route  this one is recommented
            routes.MapMvcAttributeRoutes();

            //Custom Route
            routes.MapRoute(
               "RouteName",
               "project/released/{year}/{month}",
               new { controller = "Project", action = "ByReleaseDate" },
               new { year = @"\d{4},  month = @"\d{2}"}
            );
            //
            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
            );
        }
    }
```
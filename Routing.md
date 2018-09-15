https://docs.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-2.1

```
routes.MapRoute(
    name: "default",
    template: "{controller=Home}/{action=Index}/{id?}");
```

This template matches a URL path like `/Products/Details/17` and   
extracts the route values `{ controller = Products, action = Details, id = 17 }`. The route values are determined by splitting the URL path into segments and matching each segment with the route parameter name in the route template. Route parameters are named. They're defined by enclosing the parameter name in braces { ... }.

The preceding template could also match the URL path `/` and would produce the values `{ controller = Home, action = Index }`. This occurs because the {controller} and {action} route parameters have default values and the id route parameter is optional. 

### route constraint
```
routes.MapRoute(
    name: "default",
    template: "{controller=Home}/{action=Index}/{id:int}");
```

This template **matches** a URL path like `/Products/Details/17` **but not** `/Products/Details/Apples`. The route parameter definition `{id:int}` defines a route constraint for the id route parameter. 

The following two examples create **equivalent routes**:

```
routes.MapRoute(
    name: "default_route",
    template: "{controller}/{action}/{id?}",
    defaults: new { controller = "Home", action = "Index" });

routes.MapRoute(
    name: "default_route",
    template: "{controller=Home}/{action=Index}/{id?}");
```
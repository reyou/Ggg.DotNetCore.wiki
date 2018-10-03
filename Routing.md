***

### Route templates and their behavior

![](https://res.cloudinary.com/foodception/image/upload/v1537066000/Ggg.Github/Ggg.DotNetCore/route_templates_and_their_behavior.jpg)

***
### Reserved routing names
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-2.1#reserved-routing-names  
The following keywords are reserved names and can't be used as route names or parameters:

1. action
1. area
1. controller
1. handler
1. page


***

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
***
The following example demonstrates a few more scenarios:
```
routes.MapRoute(
    name: "blog",
    template: "Blog/{*article}",
    defaults: new { controller = "Blog", action = "ReadArticle" });
```

This template matches a URL path like `/Blog/All-About-Routing/Introduction` and extracts the values `{ controller = Blog, action = ReadArticle, article = All-About-Routing/Introduction }`. The default route values for controller and action are produced by the route even though there are no corresponding route parameters in the template. Default values can be specified in the route template. The article route parameter is defined as a **catch-all by the appearance** of an asterisk * before the route parameter name. **Catch-all route parameters** capture the remainder of the URL path and can also match the empty string.

***

### Route constraints and data tokens:
```
routes.MapRoute(
    name: "us_english_products",
    template: "en-US/Products/{id}",
    defaults: new { controller = "Products", action = "Details" },
    constraints: new { id = new IntRouteConstraint() },
    dataTokens: new { locale = "en-US" });
```
This template matches a URL path like `/en-US/Products/5` and extracts the values `{ controller = Products, action = Details, id = 5 }` and the data tokens `{ locale = en-US }`.

***
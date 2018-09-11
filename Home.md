### Dependency Injection

1. **Transient** objects are always different. Note that the transient OperationId value for both the first and second requests are different for both OperationService operations and across requests. **A new instance is provided to each service and request.**
1. **Scoped** objects are the **same within a request but different across requests**.
1. **Singleton** objects are the **same for every object and every request** regardless of whether an Operation instance is provided in ConfigureServices.

***

### URL generation for Pages
https://docs.microsoft.com/en-us/aspnet/core/razor-pages/?view=aspnetcore-2.1&tabs=visual-studio#url-generation-for-pages
```
Url.Page("/Index", ...)
<a asp-page="/Index">My Index Page</a>
RedirectToPage("/Index")
```

### `<form method="POST">`
https://docs.microsoft.com/en-us/aspnet/core/razor-pages/?view=aspnetcore-2.1&tabs=visual-studio#multiple-handlers-per-page
```
@page
@model CreateFATHModel

<html>
<body>
    <p>
        Enter your name.
    </p>
    <div asp-validation-summary="All"></div>
    <form method="POST">
        <div>Name: <input asp-for="Customer.Name" /></div>
        <input type="submit" asp-page-handler="JoinList" value="Join" />
        <input type="submit" asp-page-handler="JoinListUC" value="JOIN UC" />
    </form>
</body>
</html>
```
### Configure the project to serve static files
https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-2.1#call-the-web-api-with-jquery
```
public void Configure(IApplicationBuilder app)
{
    app.UseDefaultFiles();
    app.UseStaticFiles();
    app.UseMvc();
}
```
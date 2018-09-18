***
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
### Disposal of services

https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-2.1#disposal-of-services  

The container calls Dispose for the IDisposable types it creates. If an instance is added to the container by user code, it isn't disposed automatically.

```
// Services that implement IDisposable:
public class Service1 : IDisposable {}
public class Service2 : IDisposable {}
public class Service3 : IDisposable {}

public interface ISomeService {}
public class SomeServiceImplementation : ISomeService, IDisposable {}

public void ConfigureServices(IServiceCollection services)
{
    // The container creates the following instances and disposes them automatically:
    services.AddScoped<Service1>();
    services.AddSingleton<Service2>();
    services.AddSingleton<ISomeService>(sp => new SomeServiceImplementation());

    // The container doesn't create the following instances, so it doesn't dispose of
    // the instances automatically:
    services.AddSingleton<Service3>(new Service3());
    services.AddSingleton(new Service3());
}
```

***
### Disabling ES Lint  
![](https://res.cloudinary.com/foodception/image/upload/v1536720447/Ggg.Github/Ggg.DotNetCore/eslint.jpg)

***
### PerfView is a CPU and memory performance-analysis tool

https://github.com/Microsoft/perfview

![](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/index/_static/perfview-additional-providers.png?view=aspnetcore-2.1)

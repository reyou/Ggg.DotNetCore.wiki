### Startup.cs
* https://github.com/reyou/Ggg.Autofac/blob/master/apps/app-docs/autofaccn.readthedocs.io/integration/aspnetcore/intro2quick-start-without-configurecontainer/intro/Startup.cs
````
public class Startup
{
  public Startup(IHostingEnvironment env)
  {
    // Do Startup-ish things like read configuration.
  }

  // This is the default if you don't have an environment specific method.
  // Autofac: Create the container builder.
  public void ConfigureServices(IServiceCollection services)
  {
    // Add things to the service collection.
  }

  // This only gets called if your environment is Development. The
  // default ConfigureServices won't be automatically called if this
  // one is called.
  public void ConfigureDevelopmentServices(IServiceCollection services)
  {
    // Add things to the service collection that are only for the
    // development environment.
  }

  // This is the default if you don't have an environment specific method.
  public void ConfigureContainer(ContainerBuilder builder)
  {
    // Add things to the Autofac ContainerBuilder.
  }

  // This only gets called if your environment is Production. The
  // default ConfigureContainer won't be automatically called if this
  // one is called.
  public void ConfigureProductionContainer(ContainerBuilder builder)
  {
    // Add things to the ContainerBuilder that are only for the
    // production environment.
  }

  // This is the default if you don't have an environment specific method.
  // This is where dependencies Resolved.
  public void Configure(IApplicationBuilder app, ILoggerFactory loggerFactory)
  {
    // Set up the application.
  }

  // This only gets called if your environment is Staging. The
  // default Configure won't be automatically called if this one is called.
  public void ConfigureStaging(IApplicationBuilder app, ILoggerFactory loggerFactory)
  {
    // Set up the application for staging.
  }
}
````

***

### RenderPartialAsync
````
await Html.RenderPartialAsync("/Views/ManagerHealth/PartialViews/ConfigurationView.cshtml", @Model);
````
***
### Kestrel

https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/?view=aspnetcore-2.1#kestrel  

Kestrel can be used by itself or with a reverse proxy server, such as IIS, Nginx, or Apache. A reverse proxy server receives HTTP requests from the Internet and forwards them to Kestrel after some preliminary handling.

**IIS, Nginx, and Apache can't be used without Kestrel or a custom server implementation**. ASP.NET Core was designed to run in its own process so that it can behave consistently across platforms. **IIS, Nginx, and Apache dictate their own startup procedure and environment.** To use these server technologies directly, ASP.NET Core would need to adapt to the requirements of each server. **Using a web server implementation, such as Kestrel, ASP.NET Core has control over the startup process and environment when hosted on different server technologies**.


![](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/_static/kestrel-to-internet2.png?view=aspnetcore-2.1)

![](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/_static/kestrel-to-internet.png?view=aspnetcore-2.1)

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

***
### Update ASP.NET Core
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/metapackage-app?view=aspnetcore-2.1  

To update ASP.NET Core:  
* On development machines ad build servers: Download and install the .NET Core SDK.
* On deployment servers: Download and install the .NET Core runtime.

***
### Unit Tests
https://github.com/reyou/Ggg.Csharp/wiki/Test-Project
***

# **Pact testing manual**
This repo contains a complete simple solution with pact testing implementation of the consumer and provider sides.
## WebAPI/Pact Provider
As an example WebAPI contains a simple controller with a simple service call.

**Controller Code:**
```C#
namespace WebAPI.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class ValuesController : ControllerBase
    {
        private readonly IValuesService _valuesService;

        public ValuesController(IValuesService valuesService)
        {
            _valuesService = valuesService;
        }
        // GET api/values
        [HttpGet]
        public ActionResult Get()
        {
            var result = _valuesService.GetSomeDto();
            return Ok(result);
        }
    }
}
```
**Interface implementation code:**
```C#
namespace WebAPI.Interfaces
{
    public interface IValuesService
    {
        SomeDto GetSomeDto();
    }
}
```
**Service implementation code:**
```C#
namespace WebAPI.Services
{
    public class ValuesService: IValuesService
    {
        public ValuesService()
        {
        }

        public SomeDto GetSomeDto()
        {
            return new SomeDto { NumberParam = 1, StringParam = "str" };
        }
    }
}
```

### Startup configuration
In the **ConfigureServices** part of your **Startup.cs** add link between service implementation and interface using a custom method, that can be overwritten for the test run
```C#
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Latest);
    ConfigureAdittionalServices(services); // custom method for linking services, will be overwritten in test
}
```
Implementation of the custom service linking
```C#
public virtual void ConfigureAdittionalServices(IServiceCollection services)
{
    services.AddScoped<IValuesService, ValuesService>();
}
```
### Add custom Middleware code to the configuration
Custom **Middleware** will provide an implementation of the overwrite for the **Mocked Http requests** in the tests (as the service doesn't need to hit actual endpoints for the tests)
```C#
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
///
   AddMiddleware(app);
///
}
```
**Implement adding of the custom middleware**
```C#
public virtual void AddMiddleware(IApplicationBuilder app) { }
```
### Run the API project locally
By default when you run an API project you should see the following output in your browser
```Json
{"stringParam":"str","numberParam":1}
```
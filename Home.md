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

## Pact tests
### Consumer side
To implement **Consumer** side pact tests we should include **PactNet (<=2.4.7)** in your test project and also you need to include **PactNet library** for your environment **PactNet.OSX/PactNet.Windows/PactNet.Linux**

Pact tests are running with Ruby server therefore we will need to configure the Mock of our service which will be used inside.
Also, some pact specific parameters needs to be configured for the pact output.
### Pact specific parameters
1. **SpecificationVersion** - a version of the Pact files/pact specific data structure inside of the pact file
1. **PactDir** - a location of the pact files after successful pact tests
1. **ServiceConsumer** - name of the consumer
1. **HasPactWith** - name of the provider agains which we are running the tests
### API Provider Mock
The following code will implement the config the pact configuration
```C#
namespace PactTest
{
    public class ValuesApiMock: IDisposable
    {
        private readonly IPactBuilder _pactBuilder;
        public IMockProviderService MockProviderService { get; }
        public readonly int ServicePort = 9222;

        public string ServiceUri => $"http://localhost:{ServicePort}";

        public ValuesApiMock()
        {
            var pactConfig = new PactConfig
            {
                SpecificationVersion = "2.0.0",
                PactDir = @"..\..\..\pact",
                LogDir = @".\pact_logs"
            };
            _pactBuilder = new PactBuilder(pactConfig)
                .ServiceConsumer("Values")
                .HasPactWith("otherApi");

            MockProviderService = _pactBuilder.MockService(ServicePort, new JsonSerializerSettings
            {
                ContractResolver = new CamelCasePropertyNamesContractResolver()
            });
        }
        void IDisposable.Dispose()
        {
            _pactBuilder.Build();
        }
    }
}
```
### Important step
The **Build()** function of the **PactBuilder** is a function that actually creates the pact files.
```C#
void IDisposable.Dispose()
{
    _pactBuilder.Build();
}
```
### First consumer test implementation
**Pact test**
In the test we should configure:
1. **Given** - a text representation for the Pact file of what is going to be tested
1. **UponReceiving** - a text representation for the Pact file of what type of Request is sent
1. **With** - a configuration, containing **HttpMethod**, and a url **Path**
1. **WillRespondWith** - a configuration of the expected response, containing **Status**, **Headers** and a **Body**

**PactNet Specification 2.0** provides a method **Match.Type**, that provides an implementation of the checks against **types** rather than actual values. In most cases **Consumer** will not need to check the response for a **specific value**, it only cares that **required type** of the response is returned.

At the end of the test we need to check that on our request we are actually getting what we are expecting. This is done via the **VerifyInteractions()** method;
**The full implementation of the first pact test**
```C#
namespace PactTest
{
    public class ValuesPactTest: IClassFixture<ValuesApiMock>
    {
        private readonly IMockProviderService _mockProviderService;
        private readonly string _serviceUri;
        public ValuesPactTest(ValuesApiMock fixture)
        {
            _mockProviderService = fixture.MockProviderService;
            _mockProviderService.ClearInteractions();
            _serviceUri = fixture.ServiceUri;
        }

        [Fact]
        public async Task Given_Valid_Id_Should_Return_Dto()
        {
            _mockProviderService
                .Given("Some value")
                .UponReceiving("A GET Request")
                .With(new ProviderServiceRequest
                {
                    Method = HttpVerb.Get,
                    Path = "/api/values"
                })
                .WillRespondWith(new ProviderServiceResponse
                {
                    Status = 200,
                    Headers = new Dictionary<string, object>
                    {
                        { "Content-Type", "application/json; charset=utf-8" }
                    },
                    Body = Match.Type(new { NumberParam = 888, StringParam = "fake"})
                });
            
            _mockProviderService.VerifyInteractions();
        }
    }
}
```
### First test result
As a result of the test we should get a build **Pact file** named as **{ServiceConsumer}-{HasPactWith}.json** in the configured **PactDir**, which will look like this:
```Json
{
  "consumer": {
    "name": "Values"
  },
  "provider": {
    "name": "otherApi"
  },
  "interactions": [
    {
      "description": "A GET Request",
      "providerState": "Some value",
      "request": {
        "method": "get",
        "path": "/api/values"
      },
      "response": {
        "status": 200,
        "headers": {
          "Content-Type": "application/json; charset=utf-8"
        },
        "body": {
          "numberParam": 888,
          "stringParam": "fake"
        },
        "matchingRules": {
          "$.body": {
            "match": "type"
          }
        }
      }
    }
  ],
  "metadata": {
    "pactSpecification": {
      "version": "2.0.0"
    }
  }
}
```
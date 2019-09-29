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
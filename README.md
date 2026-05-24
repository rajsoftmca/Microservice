# Microservice
Step 1: Define the Services
We’ll create two microservices:

ProductService – manages product data.

OrderService – places orders and queries product info from ProductService.

📂 Step 2: Project Setup
Use the .NET CLI to scaffold:

bash
dotnet new webapi -n ProductService
dotnet new webapi -n OrderService
This gives you two independent Web API projects.

📦 Step 3: ProductService Example
ProductService/Controllers/ProductController.cs

csharp
using Microsoft.AspNetCore.Mvc;

namespace ProductService.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class ProductController : ControllerBase
    {
        [HttpGet("{id}")]
        public IActionResult GetProduct(int id)
        {
            var product = new { Id = id, Name = "Laptop", Price = 1200 };
            return Ok(product);
        }
    }
}
Run it locally on port 5001:

bash
dotnet run --urls "http://localhost:5001"

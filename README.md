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

Got it — you want two full-fledged .NET microservices that can communicate with each other locally, without relying on cloud infrastructure. Let’s sketch out a practical setup you can run entirely on your machine.

---

## 🛠️ Step 1: Define the Services
We’ll create two microservices:
1. **ProductService** – manages product data.
2. **OrderService** – places orders and queries product info from ProductService.

---

## 📂 Step 2: Project Setup
Use the .NET CLI to scaffold:

```bash
dotnet new webapi -n ProductService
dotnet new webapi -n OrderService
```

This gives you two independent Web API projects.

---

## 📦 Step 3: ProductService Example
`ProductService/Controllers/ProductController.cs`

```csharp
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
```

Run it locally on port 5001:
```bash
dotnet run --urls "http://localhost:5001"
```

---

## 📦 Step 4: OrderService Example
`OrderService/Controllers/OrderController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Net.Http;
using System.Threading.Tasks;
using System.Text.Json;

namespace OrderService.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class OrderController : ControllerBase
    {
        private readonly HttpClient _httpClient;

        public OrderController(IHttpClientFactory httpClientFactory)
        {
            _httpClient = httpClientFactory.CreateClient();
        }

        [HttpPost("{productId}")]
        public async Task<IActionResult> PlaceOrder(int productId)
        {
            var response = await _httpClient.GetStringAsync($"http://localhost:5001/api/product/{productId}");
            var product = JsonSerializer.Deserialize<dynamic>(response);

            var order = new { OrderId = 1, Product = product, Status = "Confirmed" };
            return Ok(order);
        }
    }
}
```

Configure OrderService to run on port 5002:
```bash
dotnet run --urls "http://localhost:5002"
```

---

## 🔗 Step 5: Communication
- Start **ProductService** (`http://localhost:5001`).
- Start **OrderService** (`http://localhost:5002`).
- Call OrderService:
```bash
curl -X POST http://localhost:5002/api/order/1
```
It will internally fetch product details from ProductService and return a combined order response.

---

## 🚀 Key Notes
- This setup uses **local HTTP communication** (no cloud).
- You can extend with **Docker Compose** to orchestrate both services.
- For production-like setups, add logging, authentication, and persistence (SQL Server, SQLite, etc.).

---

Would you like me to also show you how to **dockerize both services** so they run together in containers and communicate via a local network? That way, you’ll have a more realistic microservice environment without needing the cloud.

bash
dotnet run --urls "http://localhost:5001"


Yes i have docker desktop installed
Perfect — since you already have Docker Desktop installed, let’s containerize both microservices and wire them up locally so they can talk to each other without any cloud dependency.


Perfect — since you already have Docker Desktop installed, let’s containerize both microservices and wire them up locally so they can talk to each other without any cloud dependency.

---

## 🐳 Step 1: Add Docker Support
Inside each project folder (`ProductService` and `OrderService`), create a `Dockerfile`.

**ProductService/Dockerfile**
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 5001

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "ProductService.dll"]
```

**OrderService/Dockerfile**
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 5002

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

---

## 📦 Step 2: Docker Compose
Create a `docker-compose.yml` in the root folder (outside both services):

```yaml
version: '3.9'
services:
  productservice:
    build: ./ProductService
    ports:
      - "5001:5001"

  orderservice:
    build: ./OrderService
    ports:
      - "5002:5002"
    depends_on:
      - productservice
    environment:
      - ProductServiceUrl=http://productservice:5001
```

---

## 🔗 Step 3: Update OrderService to Use Service Discovery
Modify `OrderController` in **OrderService** to use the environment variable:

```csharp
[HttpPost("{productId}")]
public async Task<IActionResult> PlaceOrder(int productId)
{
    var productServiceUrl = Environment.GetEnvironmentVariable("ProductServiceUrl");
    var response = await _httpClient.GetStringAsync($"{productServiceUrl}/api/product/{productId}");
    var product = JsonSerializer.Deserialize<dynamic>(response);

    var order = new { OrderId = 1, Product = product, Status = "Confirmed" };
    return Ok(order);
}
```

---

## 🚀 Step 4: Build & Run
From the root folder:

```bash
docker-compose up --build
```

- ProductService runs inside a container at `http://localhost:5001`
- OrderService runs inside a container at `http://localhost:5002`
- OrderService resolves ProductService via Docker’s internal DNS (`http://productservice:5001`)

---

## 🧪 Step 5: Test
Place an order:

```bash
curl -X POST http://localhost:5002/api/order/1
```

You should see a JSON response with product details embedded in the order.

---

✅ Now you have two full-fledged .NET microservices running in Docker containers, communicating locally without any cloud dependency.

Would you like me to also show you how to **add a lightweight SQL Server container** so ProductService can persist product data, making the setup closer to a real-world microservice architecture?
Yes
Great — let’s extend your Dockerized microservices setup by adding a lightweight SQL Server container so ProductService can persist product data. This will make your architecture closer to a real-world microservice system.

Great — let’s extend your Dockerized microservices setup by adding a lightweight SQL Server container so **ProductService** can persist product data. This will make your architecture closer to a real-world microservice system.

---

## 🐳 Step 1: Add SQL Server Service in Docker Compose
Update your `docker-compose.yml`:

```yaml
version: '3.9'
services:
  productservice:
    build: ./ProductService
    ports:
      - "5001:5001"
    depends_on:
      - sqlserver
    environment:
      - ConnectionStrings__DefaultConnection=Server=sqlserver;Database=ProductsDb;User Id=sa;Password=YourStrong!Passw0rd;

  orderservice:
    build: ./OrderService
    ports:
      - "5002:5002"
    depends_on:
      - productservice
    environment:
      - ProductServiceUrl=http://productservice:5001

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: sqlserver
    ports:
      - "1433:1433"
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong!Passw0rd
```

---

## 📦 Step 2: Configure ProductService to Use EF Core
Install EF Core packages in ProductService:

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

---

### Example `Product` Entity
`Models/Product.cs`
```csharp
namespace ProductService.Models
{
    public class Product
    {
        public int Id { get; set; }
        public string Name { get; set; } = "";
        public decimal Price { get; set; }
    }
}
```

---

### DbContext
`Data/ProductContext.cs`
```csharp
using Microsoft.EntityFrameworkCore;
using ProductService.Models;

namespace ProductService.Data
{
    public class ProductContext : DbContext
    {
        public ProductContext(DbContextOptions<ProductContext> options) : base(options) { }
        public DbSet<Product> Products { get; set; }
    }
}
```

---

### Register DbContext
`Program.cs`
```csharp
using Microsoft.EntityFrameworkCore;
using ProductService.Data;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<ProductContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

builder.Services.AddControllers();
var app = builder.Build();

app.MapControllers();
app.Run();
```

---

### ProductController with Persistence
```csharp
using Microsoft.AspNetCore.Mvc;
using ProductService.Data;
using ProductService.Models;

namespace ProductService.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class ProductController : ControllerBase
    {
        private readonly ProductContext _context;

        public ProductController(ProductContext context)
        {
            _context = context;
        }

        [HttpGet("{id}")]
        public IActionResult GetProduct(int id)
        {
            var product = _context.Products.Find(id);
            if (product == null) return NotFound();
            return Ok(product);
        }

        [HttpPost]
        public IActionResult AddProduct(Product product)
        {
            _context.Products.Add(product);
            _context.SaveChanges();
            return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
        }
    }
}
```

---

## 🚀 Step 3: Run & Test
1. Build and start everything:
   ```bash
   docker-compose up --build
   ```
2. Add a product:
   ```bash
   curl -X POST http://localhost:5001/api/product \
   -H "Content-Type: application/json" \
   -d '{"name":"Laptop","price":1200}'
   ```
3. Place an order:
   ```bash
   curl -X POST http://localhost:5002/api/order/1
   ```

---

✅ Now you have:
- **ProductService** persisting data in SQL Server.
- **OrderService** consuming ProductService via Docker’s internal network.
- A realistic microservice architecture running entirely on your local machine.

---

Would you like me to also show you how to **seed initial product data automatically** when the SQL Server container starts, so you don’t have to manually insert products every time?

To make two .NET microservices communicate, you don’t need the cloud — you can connect them directly using **HTTP calls** or **message queues** inside your local environment (like Docker). Since you already have Docker Desktop, here’s how communication works in your setup:

---

## 🔗 Communication in Docker
When you run both services with **Docker Compose**, Docker automatically creates a private network where each service can be reached by its **service name**.

- **ProductService** is reachable at `http://productservice:5001`
- **OrderService** is reachable at `http://orderservice:5002`

This means you don’t need to hardcode `localhost:5001` inside OrderService. Instead, you use the service name (`productservice`) — Docker resolves it internally.

---

## 🛠️ Example: OrderService Calling ProductService
In `OrderController`:

```csharp
[HttpPost("{productId}")]
public async Task<IActionResult> PlaceOrder(int productId)
{
    var productServiceUrl = Environment.GetEnvironmentVariable("ProductServiceUrl");
    var response = await _httpClient.GetStringAsync($"{productServiceUrl}/api/product/{productId}");
    var product = JsonSerializer.Deserialize<dynamic>(response);

    var order = new { OrderId = 1, Product = product, Status = "Confirmed" };
    return Ok(order);
}
```

And in `docker-compose.yml`:

```yaml
orderservice:
  build: ./OrderService
  ports:
    - "5002:5002"
  depends_on:
    - productservice
  environment:
    - ProductServiceUrl=http://productservice:5001
```

---

## 🧪 How It Works
1. **Docker DNS**: Inside the Docker network, `productservice` resolves to the ProductService container.
2. **Environment Variable**: OrderService reads `ProductServiceUrl` and uses it for HTTP calls.
3. **Communication**: OrderService sends requests to ProductService, gets JSON back, and processes it.

---

## 🚀 Testing
- Start everything:
  ```bash
  docker-compose up --build
  ```
- Add a product:
  ```bash
  curl -X POST http://localhost:5001/api/product \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop","price":1200}'
  ```
- Place an order:
  ```bash
  curl -X POST http://localhost:5002/api/order/1
  ```

---

✅ That’s how your two microservices communicate locally without cloud — via Docker’s internal networking and HTTP calls.

Would you like me to also show you how to **switch communication to asynchronous messaging** (using something like RabbitMQ or Kafka in Docker), so services don’t depend on direct HTTP calls? This is often used in real-world microservice architectures.

Excellent choice — asynchronous messaging is a powerful way to decouple microservices. Instead of OrderService calling ProductService directly over HTTP, you can let them communicate through a **message broker** like RabbitMQ or Kafka. This way, services don’t depend on each other’s availability and can scale independently.

---

## 🐇 Option 1: RabbitMQ (Lightweight & Easy)
RabbitMQ is perfect for local setups with Docker.

### Step 1: Add RabbitMQ to `docker-compose.yml`
```yaml
version: '3.9'
services:
  productservice:
    build: ./ProductService
    ports:
      - "5001:5001"
    depends_on:
      - rabbitmq
    environment:
      - RabbitMq__Host=rabbitmq
      - RabbitMq__Username=guest
      - RabbitMq__Password=guest

  orderservice:
    build: ./OrderService
    ports:
      - "5002:5002"
    depends_on:
      - rabbitmq
    environment:
      - RabbitMq__Host=rabbitmq
      - RabbitMq__Username=guest
      - RabbitMq__Password=guest

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"   # Broker port
      - "15672:15672" # Management UI
```

---

### Step 2: Install RabbitMQ Client in Both Services
```bash
dotnet add package RabbitMQ.Client
```

---

### Step 3: ProductService Publishes Messages
```csharp
using RabbitMQ.Client;
using System.Text;

public class ProductPublisher
{
    public void PublishProductCreated(int productId, string name, decimal price)
    {
        var factory = new ConnectionFactory() { HostName = "rabbitmq", UserName="guest", Password="guest" };
        using var connection = factory.CreateConnection();
        using var channel = connection.CreateModel();

        channel.QueueDeclare(queue: "products", durable: false, exclusive: false, autoDelete: false, arguments: null);

        var message = $"ProductCreated:{productId},{name},{price}";
        var body = Encoding.UTF8.GetBytes(message);

        channel.BasicPublish(exchange: "", routingKey: "products", basicProperties: null, body: body);
    }
}
```

---

### Step 4: OrderService Consumes Messages
```csharp
using RabbitMQ.Client;
using RabbitMQ.Client.Events;
using System.Text;

public class ProductConsumer
{
    public void StartListening()
    {
        var factory = new ConnectionFactory() { HostName = "rabbitmq", UserName="guest", Password="guest" };
        using var connection = factory.CreateConnection();
        using var channel = connection.CreateModel();

        channel.QueueDeclare(queue: "products", durable: false, exclusive: false, autoDelete: false, arguments: null);

        var consumer = new EventingBasicConsumer(channel);
        consumer.Received += (model, ea) =>
        {
            var body = ea.Body.ToArray();
            var message = Encoding.UTF8.GetString(body);
            Console.WriteLine($"[OrderService] Received: {message}");
        };

        channel.BasicConsume(queue: "products", autoAck: true, consumer: consumer);

        Console.WriteLine("Listening for product events...");
        Console.ReadLine();
    }
}
```

---

## 🚀 How It Works
- **ProductService** publishes a message whenever a product is created.
- **OrderService** listens to the `products` queue and reacts to new product events.
- Communication is **asynchronous** — OrderService doesn’t need ProductService to be online at the exact moment.

---

## 🧪 Testing
1. Run everything:
   ```bash
   docker-compose up --build
   ```
2. Add a product via ProductService API.
3. Watch OrderService logs — it will print the message received from RabbitMQ.

---

✅ Now your services communicate asynchronously without direct HTTP calls, making the system more resilient and scalable.

Would you like me to also show you how to **switch this setup to Kafka** for high-throughput event streaming, or keep RabbitMQ since it’s simpler for local development?

using .Net 8 create a background service that can call a web API in periodic manner
***
Of course! Here is a complete, step-by-step guide to creating a background service in .NET 8 that periodically calls a web API.

This guide follows modern .NET best practices, including:
*   Using the **Worker Service template**.
*   Using `IHttpClientFactory` for resilient and efficient HTTP calls.
*   Using the `PeriodicTimer` class for accurate, non-blocking periodic tasks.
*   Using Dependency Injection (DI) for a clean, maintainable architecture.
*   Making the service configurable via `appsettings.json`.

---

### Step 1: Create a New Worker Service Project

First, open your terminal or command prompt and create a new project using the .NET CLI.

```bash
dotnet new worker -n PeriodicApiCaller --framework net8.0
cd PeriodicApiCaller
```

This command creates a new "Worker Service" project named `PeriodicApiCaller` targeting .NET 8 and navigates into the new project directory.

The project structure will look like this:
```
/PeriodicApiCaller
|-- PeriodicApiCaller.csproj
|-- Program.cs
|-- appsettings.json
|-- appsettings.Development.json
|-- Worker.cs
```

### Step 2: Configure Settings in `appsettings.json`

We need two pieces of information for our service: the URL of the API to call and the interval between calls. Storing these in `appsettings.json` makes our service configurable without changing the code.

Open `appsettings.json` and add a new section:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "ApiSettings": {
    "Url": "https://jsonplaceholder.typicode.com/todos/1",
    "PollIntervalSeconds": 5
  }
}
```
For this example, we'll use the free JSONPlaceholder API. We've set it to poll every 5 seconds.

### Step 3: Create a Model for the API Response (Optional but Recommended)

The API endpoint `https://jsonplaceholder.typicode.com/todos/1` returns a JSON object. It's good practice to create a C# class to represent this data.

Create a new file named `Todo.cs` and add the following code:

```csharp
// Todo.cs
public class Todo
{
    public int UserId { get; set; }
    public int Id { get; set; }
    public string? Title { get; set; }
    public bool Completed { get; set; }
}
```
*Note: We use `string?` to indicate a nullable reference type, which is standard in modern .NET.*

### Step 4: Implement the Background Service

Now, let's implement the core logic. Rename the default `Worker.cs` file to something more descriptive, like `ApiPollingService.cs`.

Then, replace the contents of `ApiPollingService.cs` with the following code. Each part is explained in the comments.

```csharp
// ApiPollingService.cs
using System.Text.Json;

public class ApiPollingService : BackgroundService
{
    private readonly ILogger<ApiPollingService> _logger;
    private readonly IHttpClientFactory _httpClientFactory;
    private readonly IConfiguration _configuration;

    // We use dependency injection to get the services we need.
    public ApiPollingService(
        ILogger<ApiPollingService> logger,
        IHttpClientFactory httpClientFactory,
        IConfiguration configuration)
    {
        _logger = logger;
        _httpClientFactory = httpClientFactory;
        _configuration = configuration;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("API Polling Service is starting.");

        // Get the configuration values.
        var pollIntervalSeconds = _configuration.GetValue<int>("ApiSettings:PollIntervalSeconds", 10);
        var apiUrl = _configuration.GetValue<string>("ApiSettings:Url");

        if (string.IsNullOrEmpty(apiUrl))
        {
            _logger.LogError("API URL is not configured. Please set ApiSettings:Url in appsettings.json");
            return;
        }

        // PeriodicTimer is a modern, async-friendly way to handle timers.
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(pollIntervalSeconds));

        // The while loop continues as long as the service is not cancelled.
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            try
            {
                // Create an HttpClient instance from the factory.
                // This is the best practice for managing HttpClient lifetimes.
                var httpClient = _httpClientFactory.CreateClient();

                _logger.LogInformation("Calling API: {Url}", apiUrl);

                // Make the GET request.
                var response = await httpClient.GetAsync(apiUrl, stoppingToken);

                if (response.IsSuccessStatusCode)
                {
                    // Deserialize the JSON response into our Todo object.
                    var todo = await response.Content.ReadFromJsonAsync<Todo>(cancellationToken: stoppingToken);
                    
                    _logger.LogInformation("API Call Successful. Todo Title: '{Title}'", todo?.Title);
                }
                else
                {
                    _logger.LogWarning("API call failed with status code: {StatusCode}", response.StatusCode);
                }
            }
            catch (OperationCanceledException)
            {
                // This is expected when the application is shutting down.
                // No need to log an error.
                break;
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "An unexpected error occurred while calling the API.");
            }
        }

        _logger.LogInformation("API Polling Service is stopping.");
    }
}
```

### Step 5: Register the Services in `Program.cs`

The final step is to "wire everything up" in `Program.cs`. The worker template gives us a great starting point, but we need to:
1.  Register the `IHttpClientFactory`.
2.  Register our new `ApiPollingService` as the hosted service.

Replace the contents of `Program.cs` with this code, which uses the modern minimal hosting model:

```csharp
// Program.cs
IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices(services =>
    {
        // 1. Register IHttpClientFactory
        // This allows us to inject and use HttpClient instances in our services.
        services.AddHttpClient();

        // 2. Register our background service.
        // The AddHostedService method adds our service to the list of IHostedService
        // implementations that the host will manage (start and stop).
        services.AddHostedService<ApiPollingService>();
    })
    .Build();

host.Run();
```

### Step 6: Run the Application

You're all set! Go back to your terminal and run the application.

```bash
dotnet run
```

You will see output in the console every 5 seconds (as configured in `appsettings.json`):

```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5246
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
      Content root path: C:\dev\PeriodicApiCaller
info: PeriodicApiCaller.ApiPollingService[0]
      API Polling Service is starting.
info: PeriodicApiCaller.ApiPollingService[0]
      Calling API: https://jsonplaceholder.typicode.com/todos/1
info: PeriodicApiCaller.ApiPollingService[0]
      API Call Successful. Todo Title: 'delectus aut autem'
info: PeriodicApiCaller.ApiPollingService[0]
      Calling API: https://jsonplaceholder.typicode.com/todos/1
info: PeriodicApiCaller.ApiPollingService[0]
      API Call Successful. Todo Title: 'delectus aut autem'
... (repeats every 5 seconds) ...
```

To stop the service, press `Ctrl+C`. You will see the graceful shutdown messages:

```
info: Microsoft.Hosting.Lifetime[0]
      Application is shutting down...
info: PeriodicApiCaller.ApiPollingService[0]
      API Polling Service is stopping.
```

This demonstrates that the `CancellationToken` is working correctly to allow for a clean exit.
***
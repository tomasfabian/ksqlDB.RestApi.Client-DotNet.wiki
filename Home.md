Welcome to the `ksqlDB.RestApi.Client` wiki!

The `ksqlDB.RestApi.Client` library is a software component that provides a client-side interface for interacting with a `ksqlDB` server via its **REST API**. It is designed to simplify the process of integrating and communicating with a `ksqlDB` server in .NET applications or services.

The library abstracts the details of HTTP requests and responses, allowing developers to focus on sending queries, executing statements, and receiving results from the `ksqlDB` server using a more intuitive and high-level API.

Some key features and functionalities of the `ksqlDB.RestApi.Client` library includes:

- **Query Execution**: It allows you to send **KSQL queries** to the `ksqlDB` server for processing. This includes executing **pull queries** to retrieve data or **push queries** to continuously consume and process streaming data.

- **Statement Execution**: You can execute various types of **KSQL statements**, such as creating streams and tables, applying transformations, aggregating data, and more.

- **Result Handling**: The library provides mechanisms to handle the results returned by the `ksqlDB` server, including parsing the response data into convenient data structures for further processing and analysis.

- **Error Handling**: It supports handling and parsing errors returned by the `ksqlDB` server, allowing for graceful error handling and appropriate error reporting in the client application.

- **Configuration**: The library allows you to **configure and customize** the connection settings, authentication mechanisms, and other parameters required to establish communication with the `ksqlDB` server.

By utilizing the `ksqlDB.RestApi.Client` library, developers can streamline the integration of `ksqlDB` into their .NET applications, abstract away the complexities of the REST API communication, and focus on leveraging the power of `ksqlDB` for real-time data processing and analysis.

Install with NuGet package manager:
```
Install-Package ksqlDB.RestApi.Client
```

```C#
//Program.cs
using ksqlDb.RestApi.Client.DependencyInjection;
using ksqlDB.RestApi.Client.WorkerService;
using ksqlDB.RestApi.Client.WorkerService.ksqlDB;

IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices(services =>
    {
      var ksqlDbUrl = @"http://localhost:8088";

      services.AddDbContext<IMoviesKSqlDbContext, MoviesKSqlDbContext>(
        options =>
        {
          var setupParameters = options.UseKSqlDb(ksqlDbUrl);

          setupParameters.SetAutoOffsetReset(AutoOffsetReset.Earliest);

        }, ServiceLifetime.Transient);

      services.AddHostedService<Worker>();
    })
    .Build();

await host.RunAsync();
```

```C#
//Worker.cs
using System.Reactive.Linq;
using ksqlDB.RestApi.Client.KSql.Linq;
using ksqlDB.RestApi.Client.WorkerService.ksqlDB;
using ksqlDB.RestApi.Client.WorkerService.Models;

namespace ksqlDB.RestApi.Client.WorkerService;

public class Worker : IHostedService //BackgroundService
{
  private readonly IMoviesKSqlDbContext context;
  private readonly ILogger<Worker> logger;

  public Worker(IMoviesKSqlDbContext context, ILogger<Worker> logger)
  {
    this.context = context;
    this.logger = logger;
  }

  public  Task StartAsync(CancellationToken cancellationToken)
  {
    logger.LogInformation("Worker started at: {time}", DateTimeOffset.Now);

    SubscribeToMovies();

    return Task.CompletedTask;
  }

  private IDisposable subscription = null!;

  private void SubscribeToMovies()
  {
    subscription = context.CreateQueryStream<Movie>()
      .Where( c => !c.Title.StartsWith("Star"))
      .Subscribe(onNext: movie =>
      {
        Console.WriteLine($"{nameof(Movie)}: {movie.Id} - {movie.Title} - {movie.RowTime}");
        Console.WriteLine();
      }, onError: error => { Console.WriteLine($"Exception: {error.Message}"); }, onCompleted: () => Console.WriteLine("Completed"));
  }

  public Task StopAsync(CancellationToken cancellationToken)
  {
    logger.LogInformation("Stopping.");

    using (subscription)
    {
    }

    return Task.CompletedTask;
  }
}
```

```C#
//MoviesKSqlDbContext.cs
using ksqlDB.RestApi.Client.KSql.Linq;
using ksqlDB.RestApi.Client.KSql.Query.Context;
using ksqlDB.RestApi.Client.WorkerService.Models;

namespace ksqlDB.RestApi.Client.WorkerService.ksqlDB;

internal class MoviesKSqlDbContext : KSqlDBContext, IMoviesKSqlDbContext
{
  public MoviesKSqlDbContext(string ksqlDbUrl, ILoggerFactory loggerFactory = null)
    : base(ksqlDbUrl, loggerFactory)
  {
  }

  public MoviesKSqlDbContext(KSqlDBContextOptions contextOptions, ILoggerFactory loggerFactory = null)
    : base(contextOptions, loggerFactory)
  {
  }

  public IQbservable<Movie> Movies => CreateQueryStream<Movie>();
}

public interface IMoviesKSqlDbContext : IKSqlDBContext
{
  IQbservable<Movie> Movies { get; }
}
```

```C#
//Movie.cs
using ksqlDB.RestApi.Client.KSql.Query;

namespace ksqlDB.RestApi.Client.WorkerService.Models;

public class Movie : Record
{
  public string Title { get; set; }
  public int Id { get; set; }
  public int Release_Year { get; set; }
}
```

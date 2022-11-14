# Driver

https://github.com/mongodb/mongo-csharp-driver

## Extensions

```csharp
using Microsoft.Extensions.Configuration;
using MongoDB.Bson.Serialization;
using MongoDB.Bson.Serialization.Serializers;
using MongoDB.Driver;
using WeTest.Platform.MongoDB;

namespace Microsoft.Extensions.DependencyInjection
{
    public static class ServiceCollectionExtension
    {
        public static void AddMongoDB(this IServiceCollection services, IConfiguration configuration)
        {
            BsonSerializer.RegisterSerializer(new DateTimeSerializer(DateTimeKind.Local));
            // BsonSerializer.RegisterSerializer(new GuidSerializer(GuidRepresentation.Standard));

            string connStr = configuration.GetConnectionString("MongoDB")!;
            var clientSettings = MongoClientSettings.FromConnectionString(connStr);
            clientSettings.LinqProvider = MongoDB.Driver.Linq.LinqProvider.V3;
            clientSettings.HeartbeatInterval = TimeSpan.FromSeconds(20);
            clientSettings.HeartbeatTimeout = TimeSpan.FromSeconds(10);
#if DEBUG
            // clientSettings.LoggingSettings = new(new Logging.LoggerFactory(new[] { new Logging.Debug.DebugLoggerProvider() }));
            clientSettings.ClusterConfigurator = builder =>
            {
                builder.Subscribe<MongoDB.Driver.Core.Events.CommandStartedEvent>(e =>
                {
                    if (e.Command.Any())
                    {
                        System.Diagnostics.Debug.WriteLine($"{e.CommandName} --> {e.Command}");
                    }
                });
            };
#endif
            var client = new MongoClient(clientSettings);
            services.AddSingleton(client.GetDatabase("Test"));
        }
    }
}
```

## DateTime

`BsonSerializer.RegisterSerializer(new DateTimeSerializer(DateTimeKind.Local));`
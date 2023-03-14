# Links

https://github.com/dotnet/efcore

# Add debug log for generated sql

```csharp
            services.AddDbContext<MyDbContext>(opt =>
            {
#if DEBUG
                // See generated sql from EF Core in 'Output/Debug'
                opt.UseLoggerFactory(new LoggerFactory(new[] { new DebugLoggerProvider() }));
#endif
                opt.UseSqlServer(connStr, builder =>
                {
                    builder.CommandTimeout(3);
                });
            });
```

# Interesting codes
## IndentedStringBuilder
https://github.com/dotnet/efcore/blob/main/src/EFCore/Infrastructure/IndentedStringBuilder.cs
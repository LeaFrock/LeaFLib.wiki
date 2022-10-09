# Links


# Set Bearer Token Auth

```csharp
    builder.Services.AddSwaggerGen(opt =>
    {
        const string authName = "BearerToken";
        opt.AddSecurityDefinition(authName, new()
        {
            Type = SecuritySchemeType.Http,
            Scheme = JwtBearerDefaults.AuthenticationScheme,
            BearerFormat = "JWT",
            Description = "JWT Authorization header using the Bearer scheme."
        });
        opt.AddSecurityRequirement(new()
        {
            {
                new()
                {
                    Reference = new() { Type = ReferenceType.SecurityScheme, Id = authName }
                },
                Array.Empty<string>()
            }
        });
    });
```
# Links

https://github.com/domaindrivendev/Swashbuckle.AspNetCore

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

# Other Troubleshootings

## Nested Types

https://github.com/domaindrivendev/Swashbuckle.AspNetCore/issues/1607

https://github.com/domaindrivendev/Swashbuckle.AspNetCore/issues/2394

`opt.CustomSchemaIds(t => t.ToString().Replace('+', '_'));`

## TimeSpan

https://github.com/domaindrivendev/Swashbuckle.AspNetCore/issues/2505

```csharp
builder.Services.AddSwaggerGen(options =>
{
	options.MapType<TimeSpan>(() => new OpenApiSchema
	{
		Type = "string",
		Example = new OpenApiString("00:00:00")
	});
});
```
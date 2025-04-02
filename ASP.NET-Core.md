# OpenAPI

## Scalar

```csharp

// .NET 9+
    builder.Services.AddOpenApi(opt =>
    {
        opt.AddDocumentTransformer((document, context, cancellationToken) =>
        {
            document.Info.Title = "XXX";
            return Task.CompletedTask;
        });
    });

    if (app.Environment.IsDevelopment())
    {
        app.MapScalarApiReference("/openapi", opt =>
        {
            opt.EnabledTargets =
            [
                ScalarTarget.Http,
                ScalarTarget.JavaScript,
                ScalarTarget.CSharp,
                ScalarTarget.Swift,
                ScalarTarget.Kotlin,
                ScalarTarget.Java,
                ScalarTarget.Python,
            ];
            opt
                // The default CDN is not stable in China.
                // Default==>  https://cdn.jsdelivr.net/npm/@scalar/api-reference
                .WithCdnUrl("https://unpkg.com/@scalar/api-reference@latest/dist/browser/standalone.js") // OR: https://cdnjs.webstatic.cn/ajax/libs/scalar-api-reference/1.x.x/standalone.js
                .WithDefaultHttpClient(ScalarTarget.CSharp, ScalarClient.HttpClient)
                .WithDownloadButton(false)
                .WithTitle("XXX")
                .WithDotNetFlag(true)
                .WithTheme(ScalarTheme.Kepler);
        });
        app.MapOpenApi();
    }

```

# Peanuts

### Read string from request body

```csharp
[HttpPost]
[Consumes("text/plain")]
public async Task<IActionResult> Read([FromBody] string data)
{
    // do something async
    return Ok(data);
}
```
Need an input formatter.

```csharp
    public sealed class TextPlainInputFormatter : TextInputFormatter
    {
        public TextPlainInputFormatter()
        {
            SupportedMediaTypes.Add("text/plain");
            SupportedEncodings.Add(UTF8EncodingWithoutBOM);
            SupportedEncodings.Add(UTF16EncodingLittleEndian);
        }

        protected override bool CanReadType(Type type) => type == typeof(string);

        public override async Task<InputFormatterResult> ReadRequestBodyAsync(InputFormatterContext context, Encoding encoding)
        {
            using var streamReader = context.ReaderFactory(context.HttpContext.Request.Body, encoding);
            var data = await streamReader.ReadToEndAsync();
            return InputFormatterResult.Success(data);
        }
    }
```
And, 
`builder.Services.AddControllers(p => p.InputFormatters.Add(new TextPlainInputFormatter()));`
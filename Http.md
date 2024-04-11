## File download

```csharp
        public static string BuildContentDisposition(int type, string file)
        {
            StringBuilder sb = type switch
            {
                1 => new("attachment", 32),
                _ => new("inline", 32)
            };
            if (!string.IsNullOrEmpty(file))
            {
                var encodedFileName = UrlEncoder.Default.Encode(file);
                sb.Append(";filename=\"")
                    .Append(encodedFileName)
                    .Append("\";filename*=UTF-8''")
                    .Append(encodedFileName);
            }
            return sb.ToString();
        }
```

## Edge cases

### TransferEncodingChunked

[HttpClient ignores TransferEncodingChunked = false if content doesn't specify content length](https://github.com/dotnet/runtime/issues/30283)

#### Plan B

```csharp
        private static MediaTypeHeaderValue DefaultJsonContentType => new("application/json") { CharSet = "utf-8" };

        public static HttpContent CreateJsonContent<TModel>(TModel body)
        {
            var bytes = JsonSerializer.SerializeToUtf8Bytes(body);
            var content = new ByteArrayContent(bytes);
            content.Headers.ContentType = DefaultJsonContentType;
            return content;
        }
```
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

[HttpClient ignores TransferEncodingChunked = false if content doesn't specify content length](https://github.com/dotnet/runtime/issues/30283)
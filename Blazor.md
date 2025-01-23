# WASM

## Startup

https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/startup

https://learn.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/webassembly#compression

## JsRuntime Extensions

```csharp
        public static ValueTask<string> ReadTextFromClipboardAsync(this IJSRuntime js)
        {
            return js.InvokeAsync<string>("navigator.clipboard.readText");
        }

        public static ValueTask WriteTextToClipboardAsync(this IJSRuntime js, string text)
        {
            return js.InvokeVoidAsync("navigator.clipboard.writeText", text);
        }

        public static async Task OpenNewBrowserPageAsync(this IJSRuntime js, string url)
        {
            await js.InvokeVoidAsync("open", url, "_blank");
        }

        public static async Task<bool> ExportAsCsvAsync<TRow, TRowMap>(this IJSRuntime js, IEnumerable<TRow> rows, string filename)
            where TRowMap : ClassMap<TRow>
        {
            using var stream = new MemoryStream();
            using var sw = new StreamWriter(stream, Encoding.UTF8);
            using (var csv = new CsvWriter(sw, culture: CultureInfo.InvariantCulture, leaveOpen: true))
            {
                csv.Context.RegisterClassMap<TRowMap>();
                csv.WriteHeader<TRow>();
                csv.NextRecord();
                await csv.WriteRecordsAsync(rows);
            }
            stream.Seek(0, SeekOrigin.Begin);
            var result = await js.ExportFromStreamAsync(stream, $"{filename}.csv");
            return result;
        }

        public static Task<bool> ExportFromBytesAsync(this IJSRuntime js, byte[] bytes, string fullFilename)
            => ExportFromStreamAsync(js, new MemoryStream(bytes), fullFilename);

        public static async Task<bool> ExportFromStreamAsync(this IJSRuntime js, Stream stream, string fullFilename)
        {
            try
            {
                using var streamRef = new DotNetStreamReference(stream);
                await js.InvokeVoidAsync(JsHelper.Func_FileDownload, fullFilename, streamRef);
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
                return false;
            }
            return true;
        }
```

## Embedded Fonts

In `.csproj`,
```xml
	<EmbeddedResource Include="Fonts\msyh.ttc">
	  <CopyToOutputDirectory>Never</CopyToOutputDirectory>
	</EmbeddedResource>
```

Add codes,

```csharp
    private static FrozenDictionary<string, SKTypeface> ImportChineseFonts()
    {
        var asm = Assembly.GetExecutingAssembly();
        var resNames = asm.GetManifestResourceNames();
        if (resNames is not { Length: > 0 })
        {
            return FrozenDictionary<string, SKTypeface>.Empty;
        }
        List<SKTypeface> fonts = new(resNames.Length);
        foreach (var name in resNames)
        {
            if (name.EndsWith(".ttc", StringComparison.Ordinal))
            {
                using var fs = asm.GetManifestResourceStream(name);
                var font = SKTypeface.FromStream(fs);
                fonts.Add(font);
            }
        }
        return fonts.ToFrozenDictionary(f => f.FamilyName);
    }
```
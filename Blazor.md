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
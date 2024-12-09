# WASM

## Startup

https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/startup

https://learn.microsoft.com/zh-cn/aspnet/core/blazor/host-and-deploy/webassembly#compression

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
## XElement

### Inner XML

https://stackoverflow.com/questions/3793/best-way-to-get-innerxml-of-an-xelement

```csharp
    internal static class XmlExtension
    {
        public static string InnerXml(this XElement e)
        {
            using var reader = e.CreateReader();
            reader.MoveToContent();
            return reader.ReadInnerXml();
        }

        public static async Task<string> InnerXmlAsync(this XElement e)
        {
            using var reader = e.CreateReader();
            await reader.MoveToContentAsync();
            return await reader.ReadInnerXmlAsync();
        }
    }
```
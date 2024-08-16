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

## XmlSerializer

### Generate clean xml

```csharp
    internal static class XmlHelper
    {
        private static readonly ConcurrentDictionary<Type, XmlSerializer> _cache = new();

        private static readonly XmlRootAttribute RootAttr = new("xml");
        private static readonly XmlSerializerNamespaces DefaultNamespaces = CreateDefaultNamespaces();

        private static readonly XmlWriterSettings DefaultWriterSettings = new()
        {
            Encoding = new UTF8Encoding(false),
            Indent = false,
            OmitXmlDeclaration = true,
        };

        //private static readonly XmlReaderSettings DefaultReaderSettings = new()
        //{
        //    IgnoreComments = true,
        //    IgnoreWhitespace = true,
        //};

        public static string Serialize<TModel>(TModel model) where TModel: class
        {
            StringBuilder sb = new(64);
            using var writer = XmlWriter.Create(sb, DefaultWriterSettings);
            var serializer = _cache.GetOrAdd(model.GetType(), CreateSerializer);
            serializer.Serialize(writer, model, DefaultNamespaces);
            return sb.ToString();
        }

        private static XmlSerializerNamespaces CreateDefaultNamespaces()
        {
            var ns = new XmlSerializerNamespaces();
            ns.Add(string.Empty, string.Empty);
            return ns;
        }

        private static XmlSerializer CreateSerializer(Type type) => new(type, RootAttr);
    }
```

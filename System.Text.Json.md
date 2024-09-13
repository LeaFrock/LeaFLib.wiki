# Encoding

## CJK

```csharp

 public static JavaScriptEncoder CJKEncoder { get; } = JavaScriptEncoder.Create(UnicodeRanges.BasicLatin, UnicodeRanges.CjkUnifiedIdeographs);

 public string ToJson()
 {
            using var stream = new MemoryStream(128);
            using var writer = new Utf8JsonWriter(stream, new() { Encoder = CJKEncoder });

            writer.WriteStartObject();
            writer.WriteString("Name", "LeaFrock");
            writer.WriteEndObject();
            writer.Flush();

            string json = Encoding.UTF8.GetString(stream.ToArray());
            return json;
 }

private static readonly JsonSerializerOptions _jsonOpt = new(JsonSerializerDefaults.Web)
{
            //Json序列化时避免将C（中）J（日）K（韩）字符以及标点符号转义，以方便阅读
            Encoder = JavaScriptEncoder.Create(UnicodeRanges.BasicLatin, UnicodeRanges.CjkUnifiedIdeographs, UnicodeRanges.HalfwidthandFullwidthForms)
};

```
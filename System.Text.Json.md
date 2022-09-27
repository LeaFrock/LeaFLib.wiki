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

```
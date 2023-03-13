## Trouble shootings

### Garbled Characters

https://github.com/dotnet/sdk/issues/29151

```powershell
$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
chcp 65001
```
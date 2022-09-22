# Links

https://github.com/linq2db/linq2db.EntityFrameworkCore

# Add debug log for generated sql

```csharp
#if DEBUG
            // See generated sql from linq2db in 'Output/Debug'
            LinqToDB.Data.DataConnection.TurnTraceSwitchOn();
            LinqToDB.Data.DataConnection.WriteTraceLine = (s1, s2, level) =>
            {
                if (level == System.Diagnostics.TraceLevel.Info && s2 == nameof(LinqToDB.Data.DataConnection))
                {
                    System.Diagnostics.Debug.WriteLine(s1);
                }
            };
#endif
```
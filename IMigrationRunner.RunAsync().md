#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces').[IMigrationRunner](IMigrationRunner.md 'CSharp.Mongo.Migration.Interfaces.IMigrationRunner')

## IMigrationRunner.RunAsync() Method

Run all available migrations.

```csharp
System.Threading.Tasks.Task<CSharp.Mongo.Migration.Models.MigrationResult> RunAsync();
```

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[MigrationResult](MigrationResult.md 'CSharp.Mongo.Migration.Models.MigrationResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
Task representing a `MigrationResult` that includes which migrations were run.
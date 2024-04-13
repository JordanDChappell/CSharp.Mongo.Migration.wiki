#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces').[IMigrationRunner](IMigrationRunner.md 'CSharp.Mongo.Migration.Interfaces.IMigrationRunner')

## IMigrationRunner.RevertAsync(string) Method

Revert a specific migration.

```csharp
System.Threading.Tasks.Task<CSharp.Mongo.Migration.Models.MigrationResult> RevertAsync(string version);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RevertAsync(string).version'></a>

`version` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Unique migration version identifier.

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[MigrationResult](MigrationResult.md 'CSharp.Mongo.Migration.Models.MigrationResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
Task representing a `MigrationResult` that includes the migration that was reverted.
#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces')

## IMigrationRunner Interface

Migration runner contract, provides methods that are used to run and revert migrations.

```csharp
public interface IMigrationRunner
```

Derived  
&#8627; [MigrationRunner](MigrationRunner.md 'CSharp.Mongo.Migration.Core.MigrationRunner')

| Methods | |
| :--- | :--- |
| [RegisterLocator(IMigrationLocator)](IMigrationRunner.RegisterLocator(IMigrationLocator).md 'CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RegisterLocator(CSharp.Mongo.Migration.Interfaces.IMigrationLocator)') | Register an `IMigrationLocator` instance with the current runner instance. |
| [RevertAsync(string)](IMigrationRunner.RevertAsync(string).md 'CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RevertAsync(string)') | Revert a specific migration. |
| [RunAsync()](IMigrationRunner.RunAsync().md 'CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RunAsync()') | Run all available migrations. |

#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Helpers](CSharp.Mongo.Migration.Helpers.md 'CSharp.Mongo.Migration.Helpers').[MigrationRunnerHelper](MigrationRunnerHelper.md 'CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper')

## MigrationRunnerHelper.FindMigrationsWhereDependenciesAreMet(IEnumerable<IOrderedMigration>, IEnumerable<MigrationDocument>) Method

Find all migrations that can be run, where their dependencies have been recorded.

```csharp
public static System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IOrderedMigration> FindMigrationsWhereDependenciesAreMet(System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IOrderedMigration> migrations, System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Models.MigrationDocument> completedMigrations);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.FindMigrationsWhereDependenciesAreMet(System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IOrderedMigration_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Models.MigrationDocument_).migrations'></a>

`migrations` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[IOrderedMigration](IOrderedMigration.md 'CSharp.Mongo.Migration.Interfaces.IOrderedMigration')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')

Collection of `IOrderedMigration` instances.

<a name='CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.FindMigrationsWhereDependenciesAreMet(System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IOrderedMigration_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Models.MigrationDocument_).completedMigrations'></a>

`completedMigrations` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MigrationDocument](MigrationDocument.md 'CSharp.Mongo.Migration.Models.MigrationDocument')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')

Collection of recorded `MigrationDocument` instances.

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[IOrderedMigration](IOrderedMigration.md 'CSharp.Mongo.Migration.Interfaces.IOrderedMigration')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A collection of `IMigration` instances that can be run based on dependencies.
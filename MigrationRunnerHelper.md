#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Helpers](CSharp.Mongo.Migration.Helpers.md 'CSharp.Mongo.Migration.Helpers')

## MigrationRunnerHelper Class

Common helper methods used by the `MigrationRunner` class.

```csharp
public static class MigrationRunnerHelper
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MigrationRunnerHelper

| Methods | |
| :--- | :--- |
| [AnyMigrationsLeftToRun(IEnumerable&lt;IOrderedMigration&gt;, IEnumerable&lt;MigrationDocument&gt;)](MigrationRunnerHelper.AnyMigrationsLeftToRun(IEnumerable_IOrderedMigration_,IEnumerable_MigrationDocument_).md 'CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.AnyMigrationsLeftToRun(System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IOrderedMigration>, System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Models.MigrationDocument>)') | Determine if there are any migrations in the collection that have not been recorded. |
| [FindMigrationsWhereDependenciesAreMet(IEnumerable&lt;IOrderedMigration&gt;, IEnumerable&lt;MigrationDocument&gt;)](MigrationRunnerHelper.FindMigrationsWhereDependenciesAreMet(IEnumerable_IOrderedMigration_,IEnumerable_MigrationDocument_).md 'CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.FindMigrationsWhereDependenciesAreMet(System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IOrderedMigration>, System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Models.MigrationDocument>)') | Find all migrations that can be run, where their dependencies have been recorded. |

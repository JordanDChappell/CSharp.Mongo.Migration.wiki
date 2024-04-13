#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces')

## IMigrationLocator Interface

Migration locator contract, provides methods to retrieve migrations from different contexts.

```csharp
public interface IMigrationLocator
```

Derived  
&#8627; [AssemblyMigrationLocator](AssemblyMigrationLocator.md 'CSharp.Mongo.Migration.Core.Locators.AssemblyMigrationLocator')  
&#8627; [ProvidedMigrationLocator](ProvidedMigrationLocator.md 'CSharp.Mongo.Migration.Core.Locators.ProvidedMigrationLocator')

| Methods | |
| :--- | :--- |
| [GetAvailableMigrations(IMongoCollection&lt;MigrationDocument&gt;)](IMigrationLocator.GetAvailableMigrations(IMongoCollection_MigrationDocument_).md 'CSharp.Mongo.Migration.Interfaces.IMigrationLocator.GetAvailableMigrations(IMongoCollection<CSharp.Mongo.Migration.Models.MigrationDocument>)') | Retrieve a collection of `IMigration` instances that have not been run. |
| [GetMigration(string)](IMigrationLocator.GetMigration(string).md 'CSharp.Mongo.Migration.Interfaces.IMigrationLocator.GetMigration(string)') | Retrieve a single `IMigration` instance by unique version identifier. |

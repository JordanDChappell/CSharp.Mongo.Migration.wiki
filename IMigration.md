#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces')

## IMigration Interface

Migration script contract, provides the structure that the `MigrationRunner` requires to run and manage migrations.

```csharp
public interface IMigration
```

Derived  
&#8627; [IOrderedMigration](IOrderedMigration.md 'CSharp.Mongo.Migration.Interfaces.IOrderedMigration')

| Properties | |
| :--- | :--- |
| [Name](IMigration.Name.md 'CSharp.Mongo.Migration.Interfaces.IMigration.Name') | Human readable migration name / description. |
| [Skip](IMigration.Skip.md 'CSharp.Mongo.Migration.Interfaces.IMigration.Skip') | Flags that this migration can be skipped, implement this member with conditional logic for more powerful<br/>migration selection. |
| [Version](IMigration.Version.md 'CSharp.Mongo.Migration.Interfaces.IMigration.Version') | Unique version. |

| Methods | |
| :--- | :--- |
| [DownAsync(IMongoDatabase)](IMigration.DownAsync(IMongoDatabase).md 'CSharp.Mongo.Migration.Interfaces.IMigration.DownAsync(IMongoDatabase)') | Function run when a migration is reverted. |
| [ToDocument()](IMigration.ToDocument().md 'CSharp.Mongo.Migration.Interfaces.IMigration.ToDocument()') | Interface method to simplify mapping an `MigrationDocument` instance. |
| [UpAsync(IMongoDatabase)](IMigration.UpAsync(IMongoDatabase).md 'CSharp.Mongo.Migration.Interfaces.IMigration.UpAsync(IMongoDatabase)') | Function run when a migration is applied. |

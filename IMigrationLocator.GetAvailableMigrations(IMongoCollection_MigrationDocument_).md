#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces').[IMigrationLocator](IMigrationLocator.md 'CSharp.Mongo.Migration.Interfaces.IMigrationLocator')

## IMigrationLocator.GetAvailableMigrations(IMongoCollection<MigrationDocument>) Method

Retrieve a collection of `IMigration` instances that have not been run.

```csharp
System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IMigration> GetAvailableMigrations(IMongoCollection<CSharp.Mongo.Migration.Models.MigrationDocument> collection);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationLocator.GetAvailableMigrations(IMongoCollection_CSharp.Mongo.Migration.Models.MigrationDocument_).collection'></a>

`collection` [MongoDB.Driver.IMongoCollection](https://docs.microsoft.com/en-us/dotnet/api/MongoDB.Driver.IMongoCollection 'MongoDB.Driver.IMongoCollection')

Collection of `MigrationDocument` database entries or migrations that have been   
            applied.

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[IMigration](IMigration.md 'CSharp.Mongo.Migration.Interfaces.IMigration')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
Collection of `IMigration` instances to run.
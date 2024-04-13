#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Helpers](CSharp.Mongo.Migration.Helpers.md 'CSharp.Mongo.Migration.Helpers').[MigrationLocatorHelper](MigrationLocatorHelper.md 'CSharp.Mongo.Migration.Helpers.MigrationLocatorHelper')

## MigrationLocatorHelper.FilterCompletedMigrations(IMongoCollection<MigrationDocument>, IEnumerable<IMigration>) Method

Filter a collection of migrations to remove any that have already been recorded.

```csharp
public static System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IMigration> FilterCompletedMigrations(IMongoCollection<CSharp.Mongo.Migration.Models.MigrationDocument> collection, System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IMigration> migrations);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Helpers.MigrationLocatorHelper.FilterCompletedMigrations(IMongoCollection_CSharp.Mongo.Migration.Models.MigrationDocument_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IMigration_).collection'></a>

`collection` [MongoDB.Driver.IMongoCollection](https://docs.microsoft.com/en-us/dotnet/api/MongoDB.Driver.IMongoCollection 'MongoDB.Driver.IMongoCollection')

`MigrationDocument` database collection.

<a name='CSharp.Mongo.Migration.Helpers.MigrationLocatorHelper.FilterCompletedMigrations(IMongoCollection_CSharp.Mongo.Migration.Models.MigrationDocument_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IMigration_).migrations'></a>

`migrations` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[IMigration](IMigration.md 'CSharp.Mongo.Migration.Interfaces.IMigration')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')

Collection of `IMigration` instances.

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[IMigration](IMigration.md 'CSharp.Mongo.Migration.Interfaces.IMigration')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
Filtered collection of `IMigration` instances.
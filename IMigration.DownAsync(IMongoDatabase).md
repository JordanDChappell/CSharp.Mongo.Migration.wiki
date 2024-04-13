#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces').[IMigration](IMigration.md 'CSharp.Mongo.Migration.Interfaces.IMigration')

## IMigration.DownAsync(IMongoDatabase) Method

Function run when a migration is reverted.

```csharp
System.Threading.Tasks.Task DownAsync(IMongoDatabase database);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigration.DownAsync(IMongoDatabase).database'></a>

`database` [MongoDB.Driver.IMongoDatabase](https://docs.microsoft.com/en-us/dotnet/api/MongoDB.Driver.IMongoDatabase 'MongoDB.Driver.IMongoDatabase')

MongoDB driver `IMongoDatabase` instance.

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')  
Task representing asynchronous database operations.
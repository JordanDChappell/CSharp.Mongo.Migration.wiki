#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Infrastructure](CSharp.Mongo.Migration.Infrastructure.md 'CSharp.Mongo.Migration.Infrastructure').[DatabaseConnectionFactory](DatabaseConnectionFactory.md 'CSharp.Mongo.Migration.Infrastructure.DatabaseConnectionFactory')

## DatabaseConnectionFactory.GetDatabase(string) Method

Retrieve an instance of the MongoDB driver `IMongoDatabase` class with the provided connection.

```csharp
public static IMongoDatabase GetDatabase(string connectionString);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Infrastructure.DatabaseConnectionFactory.GetDatabase(string).connectionString'></a>

`connectionString` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

MongoDB connection uri string.

#### Returns
[MongoDB.Driver.IMongoDatabase](https://docs.microsoft.com/en-us/dotnet/api/MongoDB.Driver.IMongoDatabase 'MongoDB.Driver.IMongoDatabase')  
New or, if already connected, existing database instance with provided uri.
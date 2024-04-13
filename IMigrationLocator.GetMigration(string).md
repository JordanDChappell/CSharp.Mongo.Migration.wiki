#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces').[IMigrationLocator](IMigrationLocator.md 'CSharp.Mongo.Migration.Interfaces.IMigrationLocator')

## IMigrationLocator.GetMigration(string) Method

Retrieve a single `IMigration` instance by unique version identifier.

```csharp
CSharp.Mongo.Migration.Interfaces.IMigration? GetMigration(string version);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationLocator.GetMigration(string).version'></a>

`version` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Unique version identifier, corresponds to the `IMigration.Version` property.

#### Returns
[IMigration](IMigration.md 'CSharp.Mongo.Migration.Interfaces.IMigration')  
`IMigration` instance if found, else null.
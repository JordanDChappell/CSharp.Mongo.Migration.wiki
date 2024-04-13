#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces').[IMigrationRunner](IMigrationRunner.md 'CSharp.Mongo.Migration.Interfaces.IMigrationRunner')

## IMigrationRunner.RegisterLocator(IMigrationLocator) Method

Register an `IMigrationLocator` instance with the current runner instance.

```csharp
CSharp.Mongo.Migration.Interfaces.IMigrationRunner RegisterLocator(CSharp.Mongo.Migration.Interfaces.IMigrationLocator locator);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RegisterLocator(CSharp.Mongo.Migration.Interfaces.IMigrationLocator).locator'></a>

`locator` [IMigrationLocator](IMigrationLocator.md 'CSharp.Mongo.Migration.Interfaces.IMigrationLocator')

`IMigrationLocator` instance.

#### Returns
[IMigrationRunner](IMigrationRunner.md 'CSharp.Mongo.Migration.Interfaces.IMigrationRunner')  
The current `IMigrationRunner` instance, `this`.
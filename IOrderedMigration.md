#### [CSharp.Mongo.Migration](index.md 'index')
### [CSharp.Mongo.Migration.Interfaces](CSharp.Mongo.Migration.Interfaces.md 'CSharp.Mongo.Migration.Interfaces')

## IOrderedMigration Interface

Ordered migration script contract, uses `IMigration` as it's base.

```csharp
public interface IOrderedMigration :
CSharp.Mongo.Migration.Interfaces.IMigration
```

Implements [IMigration](IMigration.md 'CSharp.Mongo.Migration.Interfaces.IMigration')

| Properties | |
| :--- | :--- |
| [DependsOn](IOrderedMigration.DependsOn.md 'CSharp.Mongo.Migration.Interfaces.IOrderedMigration.DependsOn') | A collection of migration versions that the current migration script depends on. |

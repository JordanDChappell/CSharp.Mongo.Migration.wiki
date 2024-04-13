#### [CSharp.Mongo.Migration](index.md 'index')

## CSharp.Mongo.Migration.Interfaces Namespace

| Interfaces | |
| :--- | :--- |
| [IMigration](IMigration.md 'CSharp.Mongo.Migration.Interfaces.IMigration') | Migration script contract, provides the structure that the `MigrationRunner` requires to run and manage migrations. |
| [IMigrationLocator](IMigrationLocator.md 'CSharp.Mongo.Migration.Interfaces.IMigrationLocator') | Migration locator contract, provides methods to retrieve migrations from different contexts. |
| [IMigrationRunner](IMigrationRunner.md 'CSharp.Mongo.Migration.Interfaces.IMigrationRunner') | Migration runner contract, provides methods that are used to run and revert migrations. |
| [IOrderedMigration](IOrderedMigration.md 'CSharp.Mongo.Migration.Interfaces.IOrderedMigration') | Ordered migration script contract, uses `IMigration` as it's base. |

#### [CSharp\.Mongo\.Migration](API 'API')

## CSharp\.Mongo\.Migration Assembly
### Namespaces

<a name='CSharp.Mongo.Migration.Core'></a>

## CSharp\.Mongo\.Migration\.Core Namespace
### Classes

<a name='CSharp.Mongo.Migration.Core.MigrationRunner'></a>

## MigrationRunner Class

The core migration runner class, this is the public interface that is used to run and revert migrations\.

```csharp
public class MigrationRunner : CSharp.Mongo.Migration.Interfaces.IMigrationRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; MigrationRunner

Implements [IMigrationRunner](API#CSharp.Mongo.Migration.Interfaces.IMigrationRunner 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationRunner')

<a name='CSharp.Mongo.Migration.Core.Locators'></a>

## CSharp\.Mongo\.Migration\.Core\.Locators Namespace
### Classes

<a name='CSharp.Mongo.Migration.Core.Locators.AssemblyMigrationLocator'></a>

## AssemblyMigrationLocator Class

Locate all concrete classes that implement the \`IMigrationBase\` interface in an assembly\.

```csharp
public class AssemblyMigrationLocator : CSharp.Mongo.Migration.Interfaces.IMigrationLocator
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; AssemblyMigrationLocator

Implements [IMigrationLocator](API#CSharp.Mongo.Migration.Interfaces.IMigrationLocator 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationLocator')

<a name='CSharp.Mongo.Migration.Core.Locators.ProvidedMigrationLocator'></a>

## ProvidedMigrationLocator Class

Direct provided migration locator, accepts a collection of \`IMigrationBase\` instances\.

```csharp
public class ProvidedMigrationLocator : CSharp.Mongo.Migration.Interfaces.IMigrationLocator
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; ProvidedMigrationLocator

Implements [IMigrationLocator](API#CSharp.Mongo.Migration.Interfaces.IMigrationLocator 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationLocator')

<a name='CSharp.Mongo.Migration.DataStructure'></a>

## CSharp\.Mongo\.Migration\.DataStructure Namespace
### Classes

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph'></a>

## DirectedMigrationGraph Class

A directed graph used to contain and act upon ordered migrations\.

```csharp
public class DirectedMigrationGraph
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; DirectedMigrationGraph
### Fields

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph._allMigrations'></a>

## DirectedMigrationGraph\.\_allMigrations Field

A reference to all migrations, not just those that exist in the dependency graph\.

```csharp
private readonly IEnumerable<IMigrationBase> _allMigrations;
```

#### Field Value
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph._nodes'></a>

## DirectedMigrationGraph\.\_nodes Field

Migrations with their dependencies as graph nodes\.

```csharp
private readonly Dictionary<string,List<string>> _nodes;
```

#### Field Value
[System\.Collections\.Generic\.Dictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')
### Methods

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph.BuildGraph()'></a>

## DirectedMigrationGraph\.BuildGraph\(\) Method

Build the \`\_nodes\` dictionary from the collection of migrations\.

```csharp
private void BuildGraph();
```

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph.GetOrderedMigrations()'></a>

## DirectedMigrationGraph\.GetOrderedMigrations\(\) Method

Determine an order of nodes in the graph and return an ordered collection of migrations\.

```csharp
public System.Collections.Generic.List<CSharp.Mongo.Migration.Interfaces.IMigrationBase> GetOrderedMigrations();
```

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
An ordered collection of migrations\.

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph.IsCyclic()'></a>

## DirectedMigrationGraph\.IsCyclic\(\) Method

Determine if any cycles exist within the graph\.

```csharp
public bool IsCyclic();
```

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
True if the graph contains a cycle, else false\.

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph.IsCyclicRecursiveHelper(string,System.Collections.Generic.List_string_,System.Collections.Generic.List_string_)'></a>

## DirectedMigrationGraph\.IsCyclicRecursiveHelper\(string, List\<string\>, List\<string\>\) Method

A recursive helper function used to find cycles for a particular node in the graph\.

```csharp
private bool IsCyclicRecursiveHelper(string node, System.Collections.Generic.List<string> visitedNodes, System.Collections.Generic.List<string> recursionStack);
```
#### Parameters

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph.IsCyclicRecursiveHelper(string,System.Collections.Generic.List_string_,System.Collections.Generic.List_string_).node'></a>

`node` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

Node / migration version\.

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph.IsCyclicRecursiveHelper(string,System.Collections.Generic.List_string_,System.Collections.Generic.List_string_).visitedNodes'></a>

`visitedNodes` [System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')

A collection of nodes that have already been visited\.

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph.IsCyclicRecursiveHelper(string,System.Collections.Generic.List_string_,System.Collections.Generic.List_string_).recursionStack'></a>

`recursionStack` [System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')

A collection of nodes that are candidates for a cycle\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
True if a cycle is found containing the provided node, else false\.

<a name='CSharp.Mongo.Migration.DataStructure.DirectedMigrationGraph.TopologicalSortMigrations()'></a>

## DirectedMigrationGraph\.TopologicalSortMigrations\(\) Method

Apply a topological sort to the graph, and return migrations that have / are dependencies in the sorted order\.
Note: see https://en\.wikipedia\.org/wiki/Topological\_sorting for more info\.\`

```csharp
private System.Collections.Generic.List<CSharp.Mongo.Migration.Interfaces.IMigrationBase> TopologicalSortMigrations();
```

#### Returns
[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')  
Migrations, in a reasonable order according to dependencies\.

<a name='CSharp.Mongo.Migration.Helpers'></a>

## CSharp\.Mongo\.Migration\.Helpers Namespace
### Classes

<a name='CSharp.Mongo.Migration.Helpers.MigrationLocatorHelper'></a>

## MigrationLocatorHelper Class

Common helper methods used by \`IMigrationLocator\` instances\.

```csharp
public static class MigrationLocatorHelper
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; MigrationLocatorHelper
### Methods

<a name='CSharp.Mongo.Migration.Helpers.MigrationLocatorHelper.FilterCompletedMigrations(IMongoCollection_CSharp.Mongo.Migration.Models.MigrationDocument_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IMigrationBase_)'></a>

## MigrationLocatorHelper\.FilterCompletedMigrations\(IMongoCollection\<MigrationDocument\>, IEnumerable\<IMigrationBase\>\) Method

Filter a collection of migrations to remove any that have already been recorded\.

```csharp
public static System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IMigrationBase> FilterCompletedMigrations(IMongoCollection<CSharp.Mongo.Migration.Models.MigrationDocument> collection, System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IMigrationBase> migrations);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Helpers.MigrationLocatorHelper.FilterCompletedMigrations(IMongoCollection_CSharp.Mongo.Migration.Models.MigrationDocument_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IMigrationBase_).collection'></a>

`collection` [MongoDB\.Driver\.IMongoCollection&lt;TDocument&gt;](https://mongodb.github.io/mongo-csharp-driver/3.5.0/api/MongoDB.Driver/MongoDB.Driver.htmlMongoDB.Driver.IMongoCollection-1.html 'MongoDB\.Driver\.IMongoCollection')

\`MigrationDocument\` database collection\.

<a name='CSharp.Mongo.Migration.Helpers.MigrationLocatorHelper.FilterCompletedMigrations(IMongoCollection_CSharp.Mongo.Migration.Models.MigrationDocument_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IMigrationBase_).migrations'></a>

`migrations` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

Collection of \`IMigrationBase\` instances\.

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
Filtered collection of \`IMigrationBase\` instances\.

<a name='CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper'></a>

## MigrationRunnerHelper Class

Common helper methods used by the \`MigrationRunner\` class\.

```csharp
public static class MigrationRunnerHelper
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; MigrationRunnerHelper
### Methods

<a name='CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.AnyMigrationsLeftToRun(System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IOrderedMigration_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Models.MigrationDocument_)'></a>

## MigrationRunnerHelper\.AnyMigrationsLeftToRun\(IEnumerable\<IOrderedMigration\>, IEnumerable\<MigrationDocument\>\) Method

Determine if there are any migrations in the collection that have not been recorded\.

```csharp
public static bool AnyMigrationsLeftToRun(System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IOrderedMigration> migrations, System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Models.MigrationDocument> completedMigrations);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.AnyMigrationsLeftToRun(System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IOrderedMigration_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Models.MigrationDocument_).migrations'></a>

`migrations` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IOrderedMigration](API#CSharp.Mongo.Migration.Interfaces.IOrderedMigration 'CSharp\.Mongo\.Migration\.Interfaces\.IOrderedMigration')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

Collection of \`IOrderedMigration\` instances\.

<a name='CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.AnyMigrationsLeftToRun(System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IOrderedMigration_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Models.MigrationDocument_).completedMigrations'></a>

`completedMigrations` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[MigrationDocument](API#CSharp.Mongo.Migration.Models.MigrationDocument 'CSharp\.Mongo\.Migration\.Models\.MigrationDocument')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

Collection of recorded \`MigrationDocument\` instances\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
True if there are any migrations in the collection that have not been recorded, else false\.

<a name='CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.FindMigrationsWhereDependenciesAreMet(System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IOrderedMigration_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Models.MigrationDocument_)'></a>

## MigrationRunnerHelper\.FindMigrationsWhereDependenciesAreMet\(IEnumerable\<IOrderedMigration\>, IEnumerable\<MigrationDocument\>\) Method

Find all migrations that can be run, where their dependencies have been recorded\.

```csharp
public static System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IOrderedMigration> FindMigrationsWhereDependenciesAreMet(System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IOrderedMigration> migrations, System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Models.MigrationDocument> completedMigrations);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.FindMigrationsWhereDependenciesAreMet(System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IOrderedMigration_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Models.MigrationDocument_).migrations'></a>

`migrations` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IOrderedMigration](API#CSharp.Mongo.Migration.Interfaces.IOrderedMigration 'CSharp\.Mongo\.Migration\.Interfaces\.IOrderedMigration')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

Collection of \`IOrderedMigration\` instances\.

<a name='CSharp.Mongo.Migration.Helpers.MigrationRunnerHelper.FindMigrationsWhereDependenciesAreMet(System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Interfaces.IOrderedMigration_,System.Collections.Generic.IEnumerable_CSharp.Mongo.Migration.Models.MigrationDocument_).completedMigrations'></a>

`completedMigrations` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[MigrationDocument](API#CSharp.Mongo.Migration.Models.MigrationDocument 'CSharp\.Mongo\.Migration\.Models\.MigrationDocument')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

Collection of recorded \`MigrationDocument\` instances\.

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IOrderedMigration](API#CSharp.Mongo.Migration.Interfaces.IOrderedMigration 'CSharp\.Mongo\.Migration\.Interfaces\.IOrderedMigration')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
A collection of \`IOrderedMigration\` instances that can be run based on dependencies\.

<a name='CSharp.Mongo.Migration.Infrastructure'></a>

## CSharp\.Mongo\.Migration\.Infrastructure Namespace
### Classes

<a name='CSharp.Mongo.Migration.Infrastructure.DatabaseConnectionFactory'></a>

## DatabaseConnectionFactory Class

Manage connections to MongoDB\.

```csharp
public static class DatabaseConnectionFactory
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; DatabaseConnectionFactory
### Methods

<a name='CSharp.Mongo.Migration.Infrastructure.DatabaseConnectionFactory.GetDatabase(string)'></a>

## DatabaseConnectionFactory\.GetDatabase\(string\) Method

Retrieve an instance of the MongoDB driver \`IMongoDatabase\` class with the provided connection\.

```csharp
public static IMongoDatabase GetDatabase(string connectionString);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Infrastructure.DatabaseConnectionFactory.GetDatabase(string).connectionString'></a>

`connectionString` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

MongoDB connection uri string\.

#### Returns
[MongoDB\.Driver\.IMongoDatabase](https://mongodb.github.io/mongo-csharp-driver/3.5.0/api/MongoDB.Driver/MongoDB.Driver.htmlMongoDB.Driver.IMongoDatabase.html 'MongoDB\.Driver\.IMongoDatabase')  
New or, if already connected, existing database instance with provided uri\.

<a name='CSharp.Mongo.Migration.Interfaces'></a>

## CSharp\.Mongo\.Migration\.Interfaces Namespace
### Interfaces

<a name='CSharp.Mongo.Migration.Interfaces.IAsyncMigration'></a>

## IAsyncMigration Interface

Asynchronous script contract, provides the structure that the \`MigrationRunner\` requires to run and manage 
migrations\.

```csharp
public interface IAsyncMigration : CSharp.Mongo.Migration.Interfaces.IMigrationBase
```

Implements [IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')
### Methods

<a name='CSharp.Mongo.Migration.Interfaces.IAsyncMigration.DownAsync(IMongoDatabase)'></a>

## IAsyncMigration\.DownAsync\(IMongoDatabase\) Method

Function run when a migration is reverted\.

```csharp
System.Threading.Tasks.Task DownAsync(IMongoDatabase database);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IAsyncMigration.DownAsync(IMongoDatabase).database'></a>

`database` [MongoDB\.Driver\.IMongoDatabase](https://mongodb.github.io/mongo-csharp-driver/3.5.0/api/MongoDB.Driver/MongoDB.Driver.htmlMongoDB.Driver.IMongoDatabase.html 'MongoDB\.Driver\.IMongoDatabase')

MongoDB driver \`IMongoDatabase\` instance\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
Task representing asynchronous database operations\.

<a name='CSharp.Mongo.Migration.Interfaces.IAsyncMigration.UpAsync(IMongoDatabase)'></a>

## IAsyncMigration\.UpAsync\(IMongoDatabase\) Method

Function run when a migration is applied\.

```csharp
System.Threading.Tasks.Task UpAsync(IMongoDatabase database);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IAsyncMigration.UpAsync(IMongoDatabase).database'></a>

`database` [MongoDB\.Driver\.IMongoDatabase](https://mongodb.github.io/mongo-csharp-driver/3.5.0/api/MongoDB.Driver/MongoDB.Driver.htmlMongoDB.Driver.IMongoDatabase.html 'MongoDB\.Driver\.IMongoDatabase')

MongoDB driver \`IMongoDatabase\` instance\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
Task representing asynchronous database operations\.

<a name='CSharp.Mongo.Migration.Interfaces.IMigration'></a>

## IMigration Interface

Migration script contract, provides the structure that the \`MigrationRunner\` requires to run and manage migrations\.

```csharp
public interface IMigration : CSharp.Mongo.Migration.Interfaces.IMigrationBase
```

Implements [IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')
### Methods

<a name='CSharp.Mongo.Migration.Interfaces.IMigration.Down(IMongoDatabase)'></a>

## IMigration\.Down\(IMongoDatabase\) Method

Function run when a migration is reverted\.

```csharp
void Down(IMongoDatabase database);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigration.Down(IMongoDatabase).database'></a>

`database` [MongoDB\.Driver\.IMongoDatabase](https://mongodb.github.io/mongo-csharp-driver/3.5.0/api/MongoDB.Driver/MongoDB.Driver.htmlMongoDB.Driver.IMongoDatabase.html 'MongoDB\.Driver\.IMongoDatabase')

MongoDB driver \`IMongoDatabase\` instance\.

<a name='CSharp.Mongo.Migration.Interfaces.IMigration.Up(IMongoDatabase)'></a>

## IMigration\.Up\(IMongoDatabase\) Method

Function run when a migration is applied\.

```csharp
void Up(IMongoDatabase database);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigration.Up(IMongoDatabase).database'></a>

`database` [MongoDB\.Driver\.IMongoDatabase](https://mongodb.github.io/mongo-csharp-driver/3.5.0/api/MongoDB.Driver/MongoDB.Driver.htmlMongoDB.Driver.IMongoDatabase.html 'MongoDB\.Driver\.IMongoDatabase')

MongoDB driver \`IMongoDatabase\` instance\.

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationBase'></a>

## IMigrationBase Interface

Migration properties contract, provides the structure that is used to find and manage migrations\.

```csharp
public interface IMigrationBase
```

Derived  
&#8627; [IAsyncMigration](API#CSharp.Mongo.Migration.Interfaces.IAsyncMigration 'CSharp\.Mongo\.Migration\.Interfaces\.IAsyncMigration')  
&#8627; [IMigration](API#CSharp.Mongo.Migration.Interfaces.IMigration 'CSharp\.Mongo\.Migration\.Interfaces\.IMigration')  
&#8627; [IOrderedMigration](API#CSharp.Mongo.Migration.Interfaces.IOrderedMigration 'CSharp\.Mongo\.Migration\.Interfaces\.IOrderedMigration')
### Properties

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationBase.Name'></a>

## IMigrationBase\.Name Property

Human readable migration name / description\.

```csharp
string Name { get; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationBase.Skip'></a>

## IMigrationBase\.Skip Property

Flags that this migration can be skipped, implement this member with conditional logic for more powerful
migration selection\.

```csharp
bool Skip { get; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationBase.Version'></a>

## IMigrationBase\.Version Property

Unique version\.

```csharp
string Version { get; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
### Methods

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationBase.ToDocument()'></a>

## IMigrationBase\.ToDocument\(\) Method

Interface method to simplify mapping an \`MigrationDocument\` instance\.

```csharp
internal CSharp.Mongo.Migration.Models.MigrationDocument ToDocument();
```

#### Returns
[MigrationDocument](API#CSharp.Mongo.Migration.Models.MigrationDocument 'CSharp\.Mongo\.Migration\.Models\.MigrationDocument')

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationLocator'></a>

## IMigrationLocator Interface

Migration locator contract, provides methods to retrieve migrations from different contexts\.

```csharp
public interface IMigrationLocator
```

Derived  
&#8627; [AssemblyMigrationLocator](API#CSharp.Mongo.Migration.Core.Locators.AssemblyMigrationLocator 'CSharp\.Mongo\.Migration\.Core\.Locators\.AssemblyMigrationLocator')  
&#8627; [ProvidedMigrationLocator](API#CSharp.Mongo.Migration.Core.Locators.ProvidedMigrationLocator 'CSharp\.Mongo\.Migration\.Core\.Locators\.ProvidedMigrationLocator')
### Methods

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationLocator.GetAllMigrations()'></a>

## IMigrationLocator\.GetAllMigrations\(\) Method

Retrieve a collection of all \`IMigrationBase\` instances that can be located\.

```csharp
System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IMigrationBase> GetAllMigrations();
```

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
Collection of \`IMigrationBase\` instances/

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationLocator.GetAvailableMigrations(IMongoCollection_CSharp.Mongo.Migration.Models.MigrationDocument_)'></a>

## IMigrationLocator\.GetAvailableMigrations\(IMongoCollection\<MigrationDocument\>\) Method

Retrieve a collection of \`IMigrationBase\` instances that have not been run\.

```csharp
System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Interfaces.IMigrationBase> GetAvailableMigrations(IMongoCollection<CSharp.Mongo.Migration.Models.MigrationDocument> collection);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationLocator.GetAvailableMigrations(IMongoCollection_CSharp.Mongo.Migration.Models.MigrationDocument_).collection'></a>

`collection` [MongoDB\.Driver\.IMongoCollection&lt;TDocument&gt;](https://mongodb.github.io/mongo-csharp-driver/3.5.0/api/MongoDB.Driver/MongoDB.Driver.htmlMongoDB.Driver.IMongoCollection-1.html 'MongoDB\.Driver\.IMongoCollection')

Collection of \`MigrationDocument\` database entries or migrations that have been 
            applied\.

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
Collection of \`IMigrationBase\` instances to run\.

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationLocator.GetMigration(string)'></a>

## IMigrationLocator\.GetMigration\(string\) Method

Retrieve a single \`IMigrationBase\` instance by unique version identifier\.

```csharp
CSharp.Mongo.Migration.Interfaces.IMigrationBase? GetMigration(string version);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationLocator.GetMigration(string).version'></a>

`version` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

Unique version identifier, corresponds to the \`IMigrationBase\.Version\` property\.

#### Returns
[IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')  
\`IMigrationBase\` instance if found, else null\.

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner'></a>

## IMigrationRunner Interface

Migration runner contract, provides methods that are used to run and revert migrations\.

```csharp
public interface IMigrationRunner
```

Derived  
&#8627; [MigrationRunner](API#CSharp.Mongo.Migration.Core.MigrationRunner 'CSharp\.Mongo\.Migration\.Core\.MigrationRunner')
### Methods

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RegisterLocator(CSharp.Mongo.Migration.Interfaces.IMigrationLocator)'></a>

## IMigrationRunner\.RegisterLocator\(IMigrationLocator\) Method

Register an \`IMigrationLocator\` instance with the current runner instance\.

```csharp
CSharp.Mongo.Migration.Interfaces.IMigrationRunner RegisterLocator(CSharp.Mongo.Migration.Interfaces.IMigrationLocator locator);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RegisterLocator(CSharp.Mongo.Migration.Interfaces.IMigrationLocator).locator'></a>

`locator` [IMigrationLocator](API#CSharp.Mongo.Migration.Interfaces.IMigrationLocator 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationLocator')

\`IMigrationLocator\` instance\.

#### Returns
[IMigrationRunner](API#CSharp.Mongo.Migration.Interfaces.IMigrationRunner 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationRunner')  
The current \`IMigrationRunner\` instance, \`this\`\.

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RegisterLogger(Microsoft.Extensions.Logging.ILogger)'></a>

## IMigrationRunner\.RegisterLogger\(ILogger\) Method

Register an optional \`ILogger\` instance with the current runner instance\.

```csharp
CSharp.Mongo.Migration.Interfaces.IMigrationRunner RegisterLogger(Microsoft.Extensions.Logging.ILogger logger);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RegisterLogger(Microsoft.Extensions.Logging.ILogger).logger'></a>

`logger` [Microsoft\.Extensions\.Logging\.ILogger](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger 'Microsoft\.Extensions\.Logging\.ILogger')

\`ILogger\` instance\.

#### Returns
[IMigrationRunner](API#CSharp.Mongo.Migration.Interfaces.IMigrationRunner 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationRunner')  
The current \`IMigrationRunner\` instance, \`this\`\.

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RevertAsync(string)'></a>

## IMigrationRunner\.RevertAsync\(string\) Method

Revert a specific migration\.

```csharp
System.Threading.Tasks.Task<CSharp.Mongo.Migration.Models.MigrationResult> RevertAsync(string version);
```
#### Parameters

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RevertAsync(string).version'></a>

`version` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

Unique migration version identifier\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[MigrationResult](API#CSharp.Mongo.Migration.Models.MigrationResult 'CSharp\.Mongo\.Migration\.Models\.MigrationResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
Task representing a \`MigrationResult\` that includes the migration that was reverted\.

<a name='CSharp.Mongo.Migration.Interfaces.IMigrationRunner.RunAsync()'></a>

## IMigrationRunner\.RunAsync\(\) Method

Run all available migrations\.

```csharp
System.Threading.Tasks.Task<CSharp.Mongo.Migration.Models.MigrationResult> RunAsync();
```

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[MigrationResult](API#CSharp.Mongo.Migration.Models.MigrationResult 'CSharp\.Mongo\.Migration\.Models\.MigrationResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
Task representing a \`MigrationResult\` that includes which migrations were run\.

<a name='CSharp.Mongo.Migration.Interfaces.IOrderedMigration'></a>

## IOrderedMigration Interface

Ordered migration script contract, uses \`IMigrationBase\` as it's base\.

```csharp
public interface IOrderedMigration : CSharp.Mongo.Migration.Interfaces.IMigrationBase
```

Implements [IMigrationBase](API#CSharp.Mongo.Migration.Interfaces.IMigrationBase 'CSharp\.Mongo\.Migration\.Interfaces\.IMigrationBase')
### Properties

<a name='CSharp.Mongo.Migration.Interfaces.IOrderedMigration.DependsOn'></a>

## IOrderedMigration\.DependsOn Property

A collection of migration versions that the current migration script depends on\.

```csharp
System.Collections.Generic.IEnumerable<string> DependsOn { get; }
```

#### Property Value
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CSharp.Mongo.Migration.Models'></a>

## CSharp\.Mongo\.Migration\.Models Namespace
### Classes

<a name='CSharp.Mongo.Migration.Models.MigrationDocument'></a>

## MigrationDocument Class

Database document used to keep track of which migrations have run\.

```csharp
public class MigrationDocument
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; MigrationDocument
### Properties

<a name='CSharp.Mongo.Migration.Models.MigrationDocument.AppliedUtc'></a>

## MigrationDocument\.AppliedUtc Property

When the migration was applied to the database\.

```csharp
public System.Nullable<System.DateTime> AppliedUtc { get; set; }
```

#### Property Value
[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.DateTime](https://learn.microsoft.com/en-us/dotnet/api/system.datetime 'System\.DateTime')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CSharp.Mongo.Migration.Models.MigrationDocument.Id'></a>

## MigrationDocument\.Id Property

MongoDB \`ObjectId\` GUID\.

```csharp
public ObjectId Id { get; set; }
```

#### Property Value
[MongoDB\.Bson\.ObjectId](https://mongodb.github.io/mongo-csharp-driver/3.5.0/api/MongoDB.Bson/MongoDB.Bson.htmlMongoDB.Bson.ObjectId.-ctor.html 'MongoDB\.Bson\.ObjectId')

<a name='CSharp.Mongo.Migration.Models.MigrationDocument.Name'></a>

## MigrationDocument\.Name Property

Human readable migration name\.

```csharp
public string? Name { get; set; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CSharp.Mongo.Migration.Models.MigrationDocument.Version'></a>

## MigrationDocument\.Version Property

Unique migration version string, this could be a simple SemVer number, or a date stamp, or an issue number\.

```csharp
public string? Version { get; set; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CSharp.Mongo.Migration.Models.MigrationResult'></a>

## MigrationResult Class

Provides insights into what was completed when a migration is applied or reverted\.

```csharp
public class MigrationResult
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; MigrationResult
### Properties

<a name='CSharp.Mongo.Migration.Models.MigrationResult.Steps'></a>

## MigrationResult\.Steps Property

A collection of the migrations that were applied or reverted during operations\.

```csharp
public System.Collections.Generic.IEnumerable<CSharp.Mongo.Migration.Models.MigrationDocument> Steps { get; set; }
```

#### Property Value
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[MigrationDocument](API#CSharp.Mongo.Migration.Models.MigrationDocument 'CSharp\.Mongo\.Migration\.Models\.MigrationDocument')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')
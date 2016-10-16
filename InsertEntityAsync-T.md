# Summary
Performs an asynchronous table storage insert operation using the provided entity. If the target table does not exist, it is created. The table creation only occurs if the insert fails due to the table not existing, which optimises perf and cost for the more common case where the table does exist.

Does not echo the inserted content for maximum performance.

# Sample

```c#
// Connect to table storage
var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
var tableClient = account.CreateCloudTableClient();

// Get a table reference
var table = tableClient.GetTableReference("TestEntities");

// Use the extension method to insert an entity
await table.InsertEntityAync(entity);
```

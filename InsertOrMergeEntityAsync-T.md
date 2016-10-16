# Summary
Performs an asynchronous table storage 'insert or merge' operation using the provided entity. If the target table does not exist, it is created. The table creation only occurs if the insert fails due to the table not existing, which optimises perf and cost for the more common case where the table does exist.

This method requires an etag be provided on the specified entity in case a merge operation is performed. If the etag of the provided entity is null or empty string it is changed to * before the table operations take place. This ensures that in a merge, the merge occurs regardless of etag currently in storage (i.e a 409 conflict exception will NOT be thrown if the entity exists, regardless of it's etag).

Does not echo the inserted content for maximum performance.

# Sample

```c#
// Connect to table storage
var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
var tableClient = account.CreateCloudTableClient();

// Get a table reference
var table = tableClient.GetTableReference("TestEntities");

// Use the extension method to insert an entity
await table.InsertOrMergeEntityAsync(entity);
```

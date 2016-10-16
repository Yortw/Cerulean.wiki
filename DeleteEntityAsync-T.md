# Summary
Performs an asynchronous table storage delete operation using the provided entity. 

# Sample

```c#
// Connect to table storage
var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
var tableClient = account.CreateCloudTableClient();

// Get a table reference
var table = tableClient.GetTableReference("TestEntities");

// Use the extension method to delete an entity
await table.DeleteEntityAsync(entity);
```

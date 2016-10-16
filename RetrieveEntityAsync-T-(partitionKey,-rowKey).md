# Summary
Retrieves an entity from table storage asynchronously, using the partition and row keys specified. If the entity is not found, null is returned instead of throwing an exception.

# Sample

```c#
// Connect to table storage
var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
var tableClient = account.CreateCloudTableClient();

// Get a table reference
var table = tableClient.GetTableReference("TestEntities");

// Use the extension method to retrieve an entity
var entity = await table.RetrieveEntity("testpartitionkey", "testrowkey");
```

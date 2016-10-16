# Summary
Performs an asynchronous table storage replace operation using the provided entity. 

This method requires an etag be provided on the specified entity. If the etag of the provided entity is null or empty string it is changed to * before the table operations take place. This ensures the replace occurs regardless of the etag currently in storage (i.e a 409 conflict exception will NOT be thrown if the entity exists, regardless of it's etag).

# Sample

```c#
// Connect to table storage
var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
var tableClient = account.CreateCloudTableClient();

// Get a table reference
var table = tableClient.GetTableReference("TestEntities");

// Use the extension method to update an entity
await table.ReplaceEntityAsync(entity);
```

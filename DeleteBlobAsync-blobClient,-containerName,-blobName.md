# Summary
Asynchronously deletes a blob from a container.

# Sample
```c#
// Connect to table storage
var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
var blobClient = account.CreateCloudBlobClient();

// Use the extension method to insert an entity
await container.DeleteBlobAsync("testcontainer", "testblobname");
```
 
# Summary
Asynchronously deletes a blob from a container.

# Sample
```c#
// Connect to table storage
var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
var blobClient = account.CreateCloudBlobClient();
var container = blobClient.GetContainerReference("testcontainer");

// Use the extension method to delete a blob
await container.DeleteBlobAsync("testblobname");
```
 
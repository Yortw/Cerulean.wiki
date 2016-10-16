# Summary
Asynchronously deletes a blob if it exists, if it does not exist returns without throwing an error.

# Sample
```c#
// Connect to table storage
var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
var blobClient = account.CreateCloudBlobClient();
var blobContainer = blobClient.GetContainerReference("testcontainer");

// Use the extension method to insert an entity
await blobContainer.DeleteBlobAsync("testblobname");
```


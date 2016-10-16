# Summary
The various overloads of this method upload the contents of a System.IO.Stream to a block blob.

# Sample
```c#
// Connect to table storage
var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
var blobClient = account.CreateCloudBlobClient();

// Use the extension method to upload a blob
using (var stream = System.IO.File.OpenRead(@"c:\temp\video.mpg"))
{
  await blobClient.UploadBlockBlobFromStreamAsync("testcontainer", "testblobname", stream);
}
```
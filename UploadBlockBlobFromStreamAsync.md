# Summary
The various overloads of this method upload the contents of a System.IO.Stream to a block blob.
The default options, if not provided, uses up to 4 parallel uploads simultaneously and uploads in blocks of 1mb or less, and the [[DefaultRetryPolicy]].

If the specified container does not exist, it is created. The code is optimized for perf/cost for the case where the container does exist, the create call is only made if the upload initially fails due to the container not being found.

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
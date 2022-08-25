1. Install `Azure.Storage.Blobs` with NuGet Manager
2. Write the following code
```c#
class Program
{
   static string connectionString = "DefaultEndpointsProtocol=https;AccountName=xxxxxxxx";
   static string containerName = "iotrms-d-machinedatabackup";
   
   static void Main(string[] args)
   {
       BlobServiceClient blobServiceClient = new BlobServiceClient(connectionString);
       BlobContainerClient containerClient = blobServiceClient.GetBlobContainerClient(containerName);

       var blobs = containerClient.GetBlobs();
       foreach(var blob in blobs)
       {
           Console.WriteLine(blob.Name);
           BlobClient blobClient = containerClient.GetBlobClient(blob.Name);
           blobClient.DownloadTo(@"C:\Temp\OutputFiles\"+ blob.Name);
       }
       Console.Read();
   }
}
``` 
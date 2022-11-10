Azure Functions allows you to implement your system's logic into readily available blocks of code called functions
as requests increase, Azure Functions meets the demand with as many resources and function instances as necessary, as request fall, any extra resources and application instances drop off automatically.
| [Development Account](https://github.com/potatoscript/azure/wiki/Development-Account) | List and search for the developemnet Account and Key|

### home
|||
|---|---|
|[Azure Table Storage](#Table-Storage)|https://www.youtube.com/watch?v=HSL1poL1VR0|

### Table Storage
[home](#home)
```c#
var storageConnectionString = Environment.GetEnvironmentVariable("AzureWebJobsStorage"); // from local.settings.json file
var tableName = "alertTable";
CloudStorageAccount storageAccount;
storageAccount = CloudStorageAcount.Parse(storageConnectionString);
CloudTableClient tableClient = storageAccount.CreateCloudTableClient();
CloudTable table = tableClient.GetTableReference(tableName);

// provide hardcode data
DataEntity data = new DataEntity("abc", "123")
{
   ModelId = "888"
}
// insert the data into the storage table in azure
InsertData(table, data).Wait();

// Read data from storage table
QueryData(table, "abc" "123").Wait();
```
- Query Data
```c#
public static async Task QueryData(CloudTable table, string partitionKey, string rowKey)
{
   TableOperation tableOperation = TableOpertation.Retrieve<DataEntity>(partitionKey, rowKey);
   TableResult result = await table.ExecuteAsync(tableOperation);
   DataEntity data = result.Result as DataEntity;
   if(data!=null)
   {
      logger.LoInformation("Fetched \t[0]\t[1]\t[2]", data.PpartitionKey, data.RowKey, data.ModelId);
   }
}
```
- Insert Data
```c#
public static async Task InsertData(CloudTable table, DataEntity data)
{
   TableOperation tableOperation = TableOperation.InsertOrMerge(data);
   TableResult result = await table.ExecuteAsync(tableOperation);
   DataEntity insertData = result.Result as DataEntity;
   
   logger.LogInformation("Added Data");
}
```
- DataEntity.cs
```c#
public class DataEntity : TableEntity
{
   public DataEntity(){}
   public DataEntity(string partitionKey, string rowKey)
   {
      PartitionKey = partitionKey;
      RowKey = rowKey;
   }
   public string ModelId { get; set; }
}
```
![image](https://user-images.githubusercontent.com/55839355/201077265-c1ef7ae1-331d-4ae7-865a-c8b5a04c9ccd.png)







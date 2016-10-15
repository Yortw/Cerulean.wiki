# PrimitiveSerializingTableEntity

## Summary
The PrimitiveSerializingTableEntity is a base class for Table Storage entities that provides automatic serialization and deserialization of common types not supported out of the box. Supported types include;

* Enums
* Decimal
* Int16/short
* Byte
* Float/single
* Nullable<T> of any (non-reference) type supporting IFormattable, which includes all types listed above.

## Usage
To use this, inherit your table entity class from this one. The serialisation/deserialisation will occur automatically when used with the Azure storage library for .Net.

For example, the following sample creates an entity type with an enum & nullable decimal property, then inserts a new entity using it.

```c#
// An enum to use for sample entity
public enum TestEnum
{
	None = 0,
	TestEnumValue = 1,
	TestEnumValue2 = 2
}

// The entity class with the enum & nullable decimal properties to be handled.
// Note this class inherits from PrimitiveSerializingTableEntity, so the two
// properties below will be handled correctly by the table storage library.
public class TestTableEntity : PrimitiveSerializingTableEntity
{
	TestEnum MyProperty1 { get; set; }
	decimal? MyProperty2 { get; set; }  
}

// Sample code for using the entity - uses the table extensions from Cerulean
public void Main()
{
	// Connect to table storage
	var account = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
	var tableClient = account.CreateCloudTableClient();

	// Get a table reference and ensure table exists
	var table = tableClient.GetTableReference("TestEntities");
	table.CreateIfNotExists();

	// Create an entity instance and set the properties
	var entity = new TestTableEntity();
	entity.PartitionKey = "test";
	entity.RowKey = "test1";
	entity.MyProperty1 = TetEnum.TestEnumValue;
	entity.MyProperty2 = 1.53M;

	// Now insert the entity
	var op = TableOperation.Insert(entity);
	table.Execute(op);

}
```

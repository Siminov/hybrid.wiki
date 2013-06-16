Siminov Framework provides few event notifiers which gets triggered based on particular action. Application have to provide implementation for these event notifiers and register them with Siminov.

> <b>Note</b>
> - If you use Siminov Hybrid Framework it is mandatory to register for Events.
> - If you use only Siminov Native ORM Framework it is not mandatory to register for events.
<br>
> - <b>Event Handler:</b> It can be define in both Native and Web.
> - <b>Native Event Handler:</b> If you want to handle Event in Native then define Event Handler using Java. Specify full Java class path and name in ApplicationDescriptor.si.xml.
> - <b>Web Event Handler:</b> If you want to handle Event in Web then define Event Handler using JavaScript. Specify only JavaScript Function name in ApplicationDescriptor.si.xml.
> - <b>Both (Native/Web) Event Handler:</b> If you want to handle Event in both Native and Web then define Event Handler in both Java and JavaScript. Specify full Java class path and name in ApplicationDescriptor.si.xml, no need to define for JavaScript because Siminov will automatically accume same name for it.

***
<b>IDatabase</b> is a event handler which automatically gets triggered when action happen with database. Application have to provide implementation for <i>IDatabase</i> event notifier and register them with siminov.

```java
public interface IDatabase {

	public void openOrCreate(final DatabaseDescriptor databaseDescriptor) throws DatabaseException;

	public void close(final DatabaseDescriptor databaseDescriptor) throws DatabaseException;

	public void executeQuery(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMappingDescriptor, final String query) throws DatabaseException;

	public void executeBindQuery(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMappingDescriptor, final String query, final Iterator<Object> columnValues) throws DatabaseException;

	public Iterator<Map<String, Object>> executeFetchQuery(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMappingDescriptor, final String query) throws DatabaseException;

	public void executeMethod(final String methodName, final Object parameters) throws DatabaseException;

}

```

###### 1. Database Created - databaseCreated(DatabaseDescriptor)
It is triggered when database is created based on schema defined in DatabaseDescriptor.si.xml file. This API provides DatabaseDescriptor object for which database is created.

###### 2. Database Dropped - databaseDropped(DatabaseDescriptor)
It is triggered when database is dropped. This API provides DatabaseDescriptor object for which database is dropped.

###### 3. Table Created - tableCreated(DatabaseDescriptor, DatabaseMappingDescriptor)
It is triggered when a table is created in database. This API provides Database descriptor object and Database mapping descriptor object which describes table structure.

###### 4. Table Dropped - tableDropped(DatabaseDescriptor, DatabaseMappingDescriptor)
It is triggered when a table is deleted from database. This API provides Database descriptor object and Database mapping descriptor object for which table is dropped.

###### 5. Index Created - indexCreated(DatabaseDescriptor, DatabaseMappingDescriptor, Index)
It is triggered when a index is created on table. This API provides DatabaseMappingDescriptor and Index object which defines table and index structure.

###### 6. Index Dropped - indexDropped(DatabaseDescriptor, DatabaseMappingDescriptor, Index)
It is triggered when a index is dropped from table. This API provides Database descriptor object, Database mapping descriptor object and Index object which defines table and index for which index is dropped.

#### Example: Siminov Hybrid Template Application - IDatabase Native Event Handler

```java
public class DatabaseEventHandler implements IDatabaseEvents {

	public void databaseCreated(DatabaseDescriptor databaseDescriptor) {
		//Database Created.
	}

	public void databaseDropped(DatabaseDescriptor databaseDescriptor) {
		//Database Dropped.
	}

	public void tableCreated(DatabaseDescriptor databaseDescriptor,
			DatabaseMappingDescriptor databaseMapping) {
		//Table Created.
	}

	public void tableDropped(DatabaseDescriptor databaseDescriptor,
			DatabaseMappingDescriptor databaseMapping) {
		//Table Dropped.
	}

	public void indexCreated(DatabaseDescriptor databaseDescriptor,
			DatabaseMappingDescriptor databaseMapping, Index index) {
		//Index Created.
	}

	public void indexDropped(DatabaseDescriptor databaseDescriptor,
			DatabaseMappingDescriptor databaseMapping, Index index) {
		//Index Dropped.
	}

}
```

#### Example: Siminov Hybrid Template Application - IDatabase Web Event Handler

```javascript

function DatabaseEventHandler() {

    this.databaseCreated = function(databaseDescriptor) {
		//Database Created.
    }


    this.databaseDropped = function(databaseDescriptor) {
		//Database Dropped.
    }


    this.tableCreated = function(databaseDescriptor, databaseMappingDescriptor) {
		//Table Created.
    }


    this.tableDropped = function(databaseDescriptor, databaseMappingDescriptor) {
		//Table Dropped.
    }


    this.indexCreated = function(databaseDescriptor, databaseMappingDescriptor, index) {
		//Index Created.
    }


    this.indexDropped = function(databaseDescriptor, databaseMappingDescriptor, index) {
		//Index Dropped.
    }

}

```

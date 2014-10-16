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
public interface IDatabaseEvents {

	public void onDatabaseCreated(final DatabaseDescriptor databaseDescriptor);

	public void onDatabaseDropped(final DatabaseDescriptor databaseDescriptor);


	public void onTableCreated(final DatabaseMappingDescriptor databaseMapping);

	public void onTableDropped(final DatabaseMappingDescriptor databaseMapping);


	public void onIndexCreated(final DatabaseMappingDescriptor databaseMapping, Index index);

	public void onIndexDropped(final DatabaseMappingDescriptor databaseMapping, Index index);
	
}

```

###### 1. On Database Created - onDatabaseCreated(DatabaseDescriptor)
It is triggered when database is created based on schema defined in DatabaseDescriptor.si.xml file. This API provides DatabaseDescriptor object for which database is created.

###### 2. On Database Dropped - onDatabaseDropped(DatabaseDescriptor)
It is triggered when database is dropped. This API provides DatabaseDescriptor object for which database is dropped.

###### 3. On Table Created - onTableCreated(DatabaseDescriptor, DatabaseMappingDescriptor)
It is triggered when a table is created in database. This API provides Database descriptor object and Database mapping descriptor object which describes table structure.

###### 4. On Table Dropped - onTableDropped(DatabaseDescriptor, DatabaseMappingDescriptor)
It is triggered when a table is deleted from database. This API provides Database descriptor object and Database mapping descriptor object for which table is dropped.

###### 5. On Index Created - onIndexCreated(DatabaseDescriptor, DatabaseMappingDescriptor, Index)
It is triggered when a index is created on table. This API provides DatabaseMappingDescriptor and Index object which defines table and index structure.

###### 6. On Index Dropped - onIndexDropped(DatabaseDescriptor, DatabaseMappingDescriptor, Index)
It is triggered when a index is dropped from table. This API provides Database descriptor object, Database mapping descriptor object and Index object which defines table and index for which index is dropped.

#### Example: Siminov Hybrid Template Application - IDatabase Native Event Handler

```java
public class DatabaseEventHandler implements IDatabaseEvents {

	public void onDatabaseCreated(DatabaseDescriptor databaseDescriptor) {
		//On Database Created.
	}

	public void onDatabaseDropped(DatabaseDescriptor databaseDescriptor) {
		//On Database Dropped.
	}

	public void onTableCreated(DatabaseDescriptor databaseDescriptor,
			DatabaseMappingDescriptor databaseMapping) {
		//On Table Created.
	}

	public void onTableDropped(DatabaseDescriptor databaseDescriptor,
			DatabaseMappingDescriptor databaseMapping) {
		//On Table Dropped.
	}

	public void onIndexCreated(DatabaseDescriptor databaseDescriptor,
			DatabaseMappingDescriptor databaseMapping, Index index) {
		//On Index Created.
	}

	public void onIndexDropped(DatabaseDescriptor databaseDescriptor,
			DatabaseMappingDescriptor databaseMapping, Index index) {
		//On Index Dropped.
	}

}
```

#### Example: Siminov Hybrid Template Application - IDatabase Web Event Handler

```javascript

function DatabaseEventHandler() {

    this.onDatabaseCreated = function(databaseDescriptor) {
		//On Database Created.
    }


    this.onDatabaseDropped = function(databaseDescriptor) {
		//On Database Dropped.
    }


    this.onTableCreated = function(databaseDescriptor, databaseMappingDescriptor) {
		//On Table Created.
    }


    this.onTableDropped = function(databaseDescriptor, databaseMappingDescriptor) {
		//On Table Dropped.
    }


    this.onIndexCreated = function(databaseDescriptor, databaseMappingDescriptor, index) {
		//On Index Created.
    }


    this.onIndexDropped = function(databaseDescriptor, databaseMappingDescriptor, index) {
		//On Index Dropped.
    }

}

```

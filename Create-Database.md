Siminov provides APIs to create database, based on schema defined in DatabaseDescriptor.si.xml file.

- _**API**_: Basically Use IDatabase Interface

```java
	public void openOrCreate(final String path) throws DatabaseException;
```

> <b>Note</b>
> Generally database creation will be automatically handled by Siminov, but you can do it manually also.
> - _**Example**_: Manually Creating Database.
>
>```java
>	DatabaseDescriptor databaseDescriptor = >Resources.getInstance().getDatabaseDescriptorBasedOnName(name-of-database);
>		
>	IDatabase database = null;
>	try {
>		database = Database.createDatabase(databaseDescriptor);
>	} catch(DatabaseException databaseException) {
>		//Log It.	
>	}
>
>	try {
>		database.openOrCreate(database_path + database_name);			
>	} catch {
>		//Log It.
>	}
>```

> <b>Note</b>
> - Generally database creation will be automatically handled by siminov, but you above snippet only when you want to handle manually.

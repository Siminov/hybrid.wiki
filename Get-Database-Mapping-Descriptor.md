## 1. Get Database Mapping Descriptor API -  Native
   - 
   ```java
      public DatabaseMappingDescriptor getDatabaseMappingDescriptor() throws DatabaseException;
   ```

   - <b>Example:</b> Get Database Mapping Descriptor Object Which Contain Liquor Table
   ```java
	try {
		DatabaseMappingDescriptor databaseMappingDescriptor = new Liquor().getDatabaseMappingDescriptor();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
   ```

## 2. Get Database Mapping Descriptor API -  Web
   - 
   ```java
	this.getDatabaseMappingDescriptor = function();
   ```

   - <b>Example:</b> Get Database Mapping Descriptor Object Which Contain Liquor Table
   ```java
	  
	try {
		var databaseMappingDescriptor = new Liquor().getDatabaseMappingDescriptor();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

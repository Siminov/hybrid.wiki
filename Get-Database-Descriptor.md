## 1. Get Database Descriptor API -  Native
   - 
   ```java
          public DatabaseDescriptor getDatabaseDescriptor() throws DatabaseException;
   ```

   - <b>Example:</b> Get Database Descriptor Object Which Contain Liquor Table
   ```java
	try {
		DatabaseDescriptor databaseDescriptor = new Liquor().getDatabaseDescriptor();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
   ``` 

## 2. Get Database Descriptor API -  Web
   - 
   ```javascript
	this.getDatabaseDescriptor = function();
   ```

   - <b>Example:</b> Get Database Descriptor Object Which Contain Liquor Table

   ```javascript
	  
	try {
		var databaseDescriptor = new Liquor().getDatabaseDescriptor();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

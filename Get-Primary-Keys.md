## 1. Get Primary Keys API -  Native
   - 
   ```java
      public Iterator<String> getPrimaryKeys() throws DatabaseException;
   ```

   - <b>Example:</b> Get Primary Keys Of Liquor Table
   ```java
	try {
		Iterator<String> primaryKeys = new Liquor().getPrimaryKeys();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
   ```

## 2. Get Primary Keys API -  Web
   - 
   ```java
	this.getPrimaryKeys = function();
   ```

   - <b>Example:</b> Get Primary Keys Of Liquor Table
   ```java
	  
	try {
		var primaryKeys = new Liquor().getDatabaseDescriptor();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

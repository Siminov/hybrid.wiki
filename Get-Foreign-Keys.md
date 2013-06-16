## 1. Get Foreign Keys API -  Native
   - 
   ```java
      public Iterator<String> getForeignKeys() throws DatabaseException;
   ```

   - <b>Example:</b> Get Foreign Keys Of Liquor Table
   ```java
	try {
		Iterator<String> foreignKeys = new Liquor().getForeignKeys();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
   ```

## 2. Get Foreign Keys API -  Web
   - 
   ```java
	this.getForeignKeys = function();
   ```

   - <b>Example:</b> Get Foreign Keys Of Liquor Table
   ```java
	  
	try {
		var foreignKeys = new Liquor().getForeignKeys();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

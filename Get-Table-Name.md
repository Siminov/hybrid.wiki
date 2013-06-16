## 1. Get Table Name API -  Native
   - 
   ```java
      public String getTableName() throws DatabaseException;
   ```

   - <b>Example:</b> Get Table Name Of Liquor Object
   ```java
	try {
		String tableName = new Liquor().getTableName();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
   ```

## 2. Get Table Name API -  Web
   - 
   ```java
	this.getTableName = function();
   ```

   - <b>Example:</b> Get Table Name Of Liquor Object
   ```java
	  
	try {
		var tableName = new Liquor().getTableName();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

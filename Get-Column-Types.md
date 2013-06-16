## 1. Get Column Types API -  Native
   - 
   ```java
      public Map<String, String> getColumnTypes() throws DatabaseException;
   ```

   - <b>Example:</b> Get Column Types Of Liquor Table
   ```java
	try {
		Map<String, String> columnTypes = new Liquor().getColumnType();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
   ```

## 2. Get Column Types API -  Web
   - 
   ```java
	this.getColumnTypes = function();
   ```

   - <b>Example:</b> Get Column Types Of Liquor Table
   ```java
	  
	try {
		var columnTypes = new Liquor().getColumnTypes();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

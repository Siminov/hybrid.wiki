## 1. Get Column Names API -  Native
   - 
   ```java
      public Iterator<String> getColumnNames() throws DatabaseException;
   ```

   - <b>Example:</b> Get Column Names Of Liquor Table
   ```java
	try {
		Iterator<String> columnNames = new Liquor().getColumnNames();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
   ```

## 2. Get Database Descriptor API -  Web
   - 
   ```java
	this.getColumnNames = function();
   ```

   - <b>Example:</b> Get Column Names Of Liquor Table
   ```java
	try {
		var columNames = new Liquor().getColumnNames();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

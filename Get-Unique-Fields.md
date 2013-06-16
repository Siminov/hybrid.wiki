## 1. Get Unique Fields API -  Native
   - 
   ```java
      public Iterator<String> getUniqueFields() throws DatabaseException;
   ```

   - <b>Example:</b> Get Unique Fields Of Liquor Table
   ```java
	try {
		Iterator<String> uniqueFields = new Liquor().getUniqueFields();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
   ```

## 2. Get Unique Fields API -  Web
   - 
   ```java
	this.getUniqueFields = function();
   ```

   - <b>Example:</b> Get Unique Fields Of Liquor Table
   ```java
	  
	try {
		var uniqueFields = new Liquor().getUniqueFields();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

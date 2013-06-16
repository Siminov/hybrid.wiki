## 1. Get Mandatory Fields API -  Native
   - 
   ```java
      public Iterator<String> getMandatoryFields() throws DatabaseException;
   ```

   - <b>Example:</b> Get Mandatory Fields Of Liquor Table
   ```java
	try {
		Iterator<String> mandatoryFields = new Liquor().getMandatoryFields();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
   ```

## 2. Get Mandatory Fields API -  Web
   - 
   ```java
	this.getMandatoryFields = function();
   ```

   - <b>Example:</b> Get Mandatory Fields Of Liquor Table.
   ```java
	  
	try {
		var mandatoryFields = new Liquor().getMandatoryFields();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

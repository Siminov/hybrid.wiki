## 1. Commit Transaction API -  Native
   - 
   ```java
	public static final void commitTransaction(final DatabaseDescriptor databaseDescriptor) throws DatabaseException;
   ```

   Marks the current transaction as successful. Finally it will End a transaction.

   <b>Example:</b> Saving Liquor Within Transaction.

   ```java
	Liquor beer = new Liquor();
	beer.setLiquorType(Liquor.LIQUOR_TYPE_BEER);
	beer.setDescription(applicationContext.getString(R.string.beer_description));
	beer.setHistory(applicationContext.getString(R.string.beer_history));
	beer.setLink(applicationContext.getString(R.string.beer_link));
	beer.setAlcholContent(applicationContext.getString(R.string.beer_alchol_content));

	DatabaseDescriptor databaseDescriptor = beer.getDatabaseDescriptor();
  
	try {
		Database.beginTransaction(databaseDescriptor);
	
		beer.save();
  
		Database.commitTransaction(databaseDescriptor);
	} catch(DatabaseException de) {
		//Log it.
	} finally {
		Database.endTransaction(databaseDescriptor);
	}
   ```

## 2. Commit Transaction API -  Web
   - 
   ```java
	this.commitTransaction = function();
   ```
   Marks the current transaction as successful. Finally it will End a transaction.

  <b>Example</b>:    
  ```java
	var beer = new Liquor();
	beer.setLiquorType(Liquor.LIQUOR_TYPE_BEER);
	beer.setDescription(Constants.beer_description));
	beer.setHistory(Constants.beer_history));
	beer.setLink(Constants.beer_link));
	beer.setAlcholContent(Constants.beer_alchol_content));

	var databaseDescriptor = beer.getDatabaseDescriptor();
  
	try {
		Database.beginTransaction(databaseDescriptor);
	
		beer.save();
  
		Database.commitTransaction(databaseDescriptor);
	} catch(DatabaseException de) {
		//Log it.
	} finally {
		Database.endTransaction(databaseDescriptor);
	}

  ```
   
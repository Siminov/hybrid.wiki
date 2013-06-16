## 1. Begin Transaction API -  Native
   - 
   ```java
	public static final void beginTransaction(final DatabaseDescriptor databaseDescriptor) throws DatabaseException;
   ```

   Begins a transaction in EXCLUSIVE mode.
   <p>
   Transactions can be nested. When the outer transaction is ended all of the work done in that transaction and all of the nested transactions will be committed or rolled back. The changes will be rolled back if any transaction is ended without being marked as clean(by calling <i>commitTransaction</i>). Otherwise they will be committed.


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

## 2. Begin Transaction API -  Web
   - 
   ```java
	this.beginTransaction = function();
   ```
   Begins a transaction in \textbf{EXCLUSIVE} mode.
   <p>
   Transactions can be nested. When the outer transaction is ended all of the work done in that transaction and all of the nested transactions will be committed or rolled back. The changes will be rolled back if any transaction is ended without being marked as clean(by calling commitTransaction). Otherwise they will be committed.

  <b>Example</b>:    
  ```java
	var beer = new Liquor();
	beer.setLiquorType(Liquor.LIQUOR_TYPE_BEER);
	beer.setDescription(Constants.beer_description));
	beer.setHistory(Constants.beer_history));
	beer.setLink(Constants.beer_link));
	beer.setAlcholContent(Constants.beer_alchol_content));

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
   
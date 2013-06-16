## 1. Save Or Update API -  Native
   - 
   ```java
          public final void saveOrUpdate() throws DatabaseException;
   ```

   > <b>Note</b>
   > - If tuple is not present in table then it will insert it into table else it will update the tuple.

   - <b>Example:</b> Save Or Update Liquor Object.

   ```java
	Liquor beer = new Liquor();
	beer.setLiquorType(Liquor.LIQUOR_TYPE_BEER);
	beer.setDescription(applicationContext.getString(R.string.beer_description));
	beer.setHistory(applicationContext.getString(R.string.beer_history));
	beer.setLink(applicationContext.getString(R.string.beer_link));
	beer.setAlcholContent(applicationContext.getString(R.string.beer_alchol_content));
  
	try {
		beer.saveOrUpdate();
	} catch(DatabaseException de) {
		//Log it.
	}
   ```

## 2. Save Or Update API -  Web
   - 
   ```javascript
	this.saveOrUpdate = function();
   ```

   > <b>Note</b>
   > - If tuple is not present in table then it will insert it into table else it will update the tuple.

   - <b>Example:</b> Save Or Update Liquor Object.

   ```javascript
	var beer = new Liquor();
	beer.setLiquorType(Liquor.LIQUOR_TYPE_BEER);
	beer.setDescription(applicationContext.getString(R.string.beer_description));
	beer.setHistory(applicationContext.getString(R.string.beer_history));
	beer.setLink(applicationContext.getString(R.string.beer_link));
	beer.setAlcholContent(applicationContext.getString(R.string.beer_alchol_content));
  
	try {
		beer.saveOrUpdate();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

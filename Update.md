## 1. Update API -  Native
   - 
   ```java
          public final void update() throws DatabaseException;
   ```

   - <b>Example:</b> Updating Liquor Object.

   ```java
	Liquor beer = new Liquor();
	beer.setLiquorType(Liquor.LIQUOR_TYPE_BEER);
	beer.setDescription(applicationContext.getString(R.string.beer_description));
	beer.setHistory(applicationContext.getString(R.string.beer_history));
	beer.setLink(applicationContext.getString(R.string.beer_link));
	beer.setAlcholContent(applicationContext.getString(R.string.beer_alchol_content));
  
	try {
		beer.update();
	} catch(DatabaseException de) {
		//Log it.
	}
   ```

## 2. Update API -  Web
   - 
   ```javascript
	this.update = function();
   ```

   - <b>Example:</b> Updating Liquor Object.

   ```javascript
	var beer = new Liquor();
	beer.setLiquorType(Liquor.LIQUOR_TYPE_BEER);
	beer.setDescription(applicationContext.getString(R.string.beer_description));
	beer.setHistory(applicationContext.getString(R.string.beer_history));
	beer.setLink(applicationContext.getString(R.string.beer_link));
	beer.setAlcholContent(applicationContext.getString(R.string.beer_alchol_content));
  
	try {
		beer.update();
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

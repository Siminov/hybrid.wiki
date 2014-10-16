Database and its table creation is automatically handled by Siminov. Table structure is defined using database mapping descriptor.

<p>
Database class also provides API to create table programmatically:


- API: Create table programmatically - Native
```java
	public void createTable() throws DatabaseException;
```

- API: Create table programmatically - Hybrid
```javascript
	function createTable() {};
```


- Example: Create table programmatically - Native
```java
	
	Liquor liquor = new Liquor();
	
	try {
		liquor.createTable();
	} catch(DatabaseException databaseException) {
		//Log It
	}
```

- Example: Create table programmatically - Web
```javascript
	
	var liquor = new Liquor();
	
	try {
		liquor.createTable();
	} catch(DatabaseException databaseException) {
		//Log It
	}
```

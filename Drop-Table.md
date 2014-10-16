Database class provides following API's to drop a table.

```java
	public void dropTable() throws DatabaseException;
```

```javascript
	function dropTable() {};
```


<b>Example</b>: Drop Liquor Table Through Liquor Class Object - Native

```java
	try {
		new Liquor().dropTable();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```


<b>Example</b>: Drop Liquor Table Through Liquor Class Object - Hybrid

```javascript
	try {
		new Liquor().dropTable();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```

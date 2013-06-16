## 1. Count API -  Native
   - 
   ```java
      public ICount count() throws DatabaseException;
   ```
   Returns the count of rows based on information provided.
   
   _**ICount**_: Exposes API's to get count of the number of times that X is not NULL in a group. The count(*) function (with no arguments) returns the total number of rows in the group.

   ```java
public interface ICount {

	public ICount distinct();
	
	public ICountClause where(String column);
	
	public ICount whereClause(String whereClause);
	
	public ICountClause and(String column);
	
	public ICountClause or(String column);

	public ICount groupBy(String...columns);
	
	public ICountClause having(String column);

	public ICount havingClause(String havingClause);
	
	public ICount column(String column);
	
	public Object execute() throws DatabaseException;
	
}

   ```

   _**ICountClause**_: Exposes API's to provide condition on where clause to calculate count.
   ```java
public interface ICountClause {

	/**
	 * Used to specify EQUAL TO (=) condition.
	 * @param value Value for which EQUAL TO (=) condition will be applied.
	 * @return ICount Interface.
	 */
	public ICount equalTo(String value);

	/**
	 * Used to specify NOT EQUAL TO (!=) condition.
	 * @param value Value for which NOT EQUAL TO (=) condition will be applied.
	 * @return ICount Interface.
	 */
	public ICount notEqualTo(String value);
	
	/**
	 * Used to specify GREATER THAN (>) condition.
	 * @param value Value for while GREATER THAN (>) condition will be specified.
	 * @return ICount Interface.
	 */
	public ICount greaterThan(String value);
	
	/**
	 * Used to specify GREATER THAN EQUAL (>=) condition.
	 * @param value Value for which GREATER THAN EQUAL (>=) condition will be specified.
	 * @return ICount Interface.
	 */
	public ICount greaterThanEqual(String value);
	
	/**
	 * Used to specify LESS THAN (<) condition.
	 * @param value Value for which LESS THAN (<) condition will be specified.
	 * @return ICount Interface.
	 */
	public ICount lessThan(String value);
	
	/**
	 * Used to specify LESS THAN EQUAL (<=) condition.
	 * @param value Value for which LESS THAN EQUAL (<=) condition will be specified.
	 * @return ICount Interface.
	 */
	public ICount lessThanEqual(String value);
	
	/**
	 * Used to specify BETWEEN condition.
	 * @param start Start Range.
	 * @param end End Range.
	 * @return ICount Interface.
	 */
	public ICount between(String start, String end);
	
	/**
	 * Used to specify LIKE condition.
	 * @param like LIKE condition.
	 * @return ICount Interface.
	 */
	public ICount like(String like);
	
	/**
	 * Used to specify IN condition.
	 * @param values Values for IN condition.
	 * @return ICount Interface.
	 */
	public ICount in(String...values);

}

   ```
   

## 2. Count API -  Web
   - 
   ```java
	this.count = function();
   ```

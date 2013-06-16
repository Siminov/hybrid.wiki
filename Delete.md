## 1. Delete API -  Native
   - 
   ```java
          public IDelete delete() throws DatabaseException;
   ```

   _**IDelete**_
   ```java

public interface IDelete {

	public String INTERFACE_NAME = IDelete.class.getName();

	
	/**
	 * Column name of which condition will be specified.
	 * @param column Name of column.
	 * @return IDeleteClause Interface.
	 */
	public IDeleteClause where(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param whereClause Manually created where clause.
	 * @return IDelete Interface.
	 */
	public IDelete whereClause(String whereClause); 

	/**
	 * Used to specify AND condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return IDeleteClause Interface.
	 */
	public IDeleteClause and(String column);
	
	/**
	 * Used to specify OR condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return IDeleteClause Interface.
	 */
	public IDeleteClause or(String column);

	
	/**
	 * Used to delete, this method should be called in last to delete tuples from table.
	 * @throws DatabaseException Throws exception if any error occur while deleting tuples from table. 
	 */
	public Object execute() throws DatabaseException;

}
   ```

   _**IDeleteClause**_: 

   ```java
public interface IDeleteClause {

	public String INTERFACE_NAME = IDeleteClause.class.getName();

	
	/**
	 * Used to specify EQUAL TO (=) condition.
	 * @param value Value for which EQUAL TO (=) condition will be applied.
	 * @return IDelete Interface.
	 */
	public IDelete equalTo(String value);

	/**
	 * Used to specify NOT EQUAL TO (!=) condition.
	 * @param value Value for which NOT EQUAL TO (=) condition will be applied.
	 * @return IDelete Interface.
	 */
	public IDelete notEqualTo(String value);
	
	/**
	 * Used to specify GREATER THAN (>) condition.
	 * @param value Value for while GREATER THAN (>) condition will be specified.
	 * @return IDelete Interface.
	 */
	public IDelete greaterThan(String value);
	
	/**
	 * Used to specify GREATER THAN EQUAL (>=) condition.
	 * @param value Value for which GREATER THAN EQUAL (>=) condition will be specified.
	 * @return IDelete Interface.
	 */
	public IDelete greaterThanEqual(String value);
	
	/**
	 * Used to specify LESS THAN (<) condition.
	 * @param value Value for which LESS THAN (<) condition will be specified.
	 * @return IDelete Interface.
	 */
	public IDelete lessThan(String value);
	
	/**
	 * Used to specify LESS THAN EQUAL (<=) condition.
	 * @param value Value for which LESS THAN EQUAL (<=) condition will be specified.
	 * @return IDelete Interface.
	 */
	public IDelete lessThanEqual(String value);
	
	/**
	 * Used to specify BETWEEN condition.
	 * @param start Start Range.
	 * @param end End Range.
	 * @return IDelete Interface.
	 */
	public IDelete between(String start, String end);
	
	/**
	 * Used to specify LIKE condition.
	 * @param like LIKE condition.
	 * @return IDelete Interface.
	 */
	public IDelete like(String like);
	
	/**
	 * Used to specify IN condition.
	 * @param values Values for IN condition.
	 * @return IDelete Interface.
	 */
	public IDelete in(String...values);

}
   ```

   - <b>Example</b> Siminov Hybrid Template Application

   ```java

	Liquor liquor = new Liquor();
	liquor.delete().execute();

   ```

## 2. Delete API -  Web
   - 
   ```javascript
          this.delete = function();
   ```

   _**IDelete**_
   ```javascript

function IDelete(select) {

	return {
	
		interfaceName : "IDelete",
		
		where : select.where,
		
		whereClause : select.whereClause,
		
		and : select.and,
		
        or : select.or,

        execute : select.execute
		
	}

}
   ```

   _**IDeleteClause**_

   ```java
function IDeleteClause(clause) {

    return {

        interfaceName : "IDeleteClause",

        equalTo : clause.equalTo,

        notEqualTo : clause.notEqualTo,

        greaterThan : clause.greaterThan,

        greaterThanEqual : clause.greaterThanEqual,

        lessThan : clause.lessThan,

        lessThanEqual : clause.lessThanEqual,

        between : clause.between,

        like : clause.like,

        'in' : clause['in']

    }

}
   ```

   - <b>Example</b> Siminov Hybrid Template Application

   ```java

	var liquor = new Liquor();
	liquor.delete().execute();

   ```

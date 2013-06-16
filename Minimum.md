## 1. Minimum API -  Native
   - 
   ```java
      public IMinimum min() throws DatabaseException;
   ```
   Returns the minimum based on column name provided.
   
   _**IMinimum**_: Exposes API's to returns the minimum non-NULL value of all values in the group. The minimum value is the first non-NULL value that would appear in an ORDER BY of the column. Aggregate min() returns NULL if and only if there are no non-NULL values in the group.

   ```java
public interface IMin {

	public IMinClause where(String column);
	
	public IMin whereClause(String whereClause);
	
	public IMinClause and(String column);
	
	public IMinClause or(String column);

	public IMin groupBy(String...columns);
	
	public IMinClause having(String column);

	public IMin havingClause(String havingClause);
	
	public IMin column(String column);
	
	public Object execute() throws DatabaseException;

}

   ```

   _**IMinimumClause**_: Exposes API's to provide condition on where clause to calculate minimum.
   ```java
public interface IMinClause {

	public IMin equalTo(String value);

	public IMin notEqualTo(String value);
	
	public IMin greaterThan(String value);
	
	public IMin greaterThanEqual(String value);
	
	public IMin lessThan(String value);
	
	public IMin lessThanEqual(String value);
	
	public IMin between(String start, String end);
	
	public IMin like(String like);
	
	public IMin in(String...values);
	
}

   ```
   - <b>Example:</b> 
   ```java
	int minimum = 0;
	
	try {
		minimum = new Liquor().min()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	}
   ```

## 2. Minimum API -  Web
   - 
   ```java
	this.min = function();
   ```
   Returns the minimum based on column name provided.
   
   _**IMinimum**_: Exposes API's to returns the minimum non-NULL value of all values in the group. The minimum value is the first non-NULL value that would appear in an ORDER BY of the column. Aggregate min() returns NULL if and only if there are no non-NULL values in the group.

   ```java
function IMin(select) {

    return {

        interfaceName : "IMin",

        where : select.where,

        whereClause : select.whereClause,

        and : select.and,

        or : select.or,

        groupBy : select.groupBy,

        having : select.having,

        havingClause : select.havingClause,

        column : select.column,

        execute : select.execute

    }

}
   ```

   _**IMinimumClause**_: Exposes API's to provide condition on where clause to calculate minimum.
   ```java
function IMinClause(clause) {

    return {

        interfaceName : "IMinClause",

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
 
   - <b>Example:</b> 

   ```java
	var minimum = 0;
	
	try {
		minimum = new Liquor().min()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	}
	
   ```   

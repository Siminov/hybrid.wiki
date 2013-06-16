## 1. Maximum API -  Native
   - 
   ```java
      public IMaximum max() throws DatabaseException;
   ```
   Returns the maximum based on column name provided.
   
   _**IMaximum**_: Exposes API's to returns the maximum value of all values in the group. The maximum value is the value that would be returned last in an ORDER BY on the same column. Aggregate max() returns NULL if and only if there are no non-NULL values in the group.


   ```java
public interface IMax {

	public IMaxClause where(String column);
	
	public IMax whereClause(String whereClause);
	
	public IMaxClause and(String column);
	
	public IMaxClause or(String column);

	public IMax groupBy(String...columns);
	
	public IMaxClause having(String column);

	public IMax havingClause(String havingClause);
	
	public IMax column(String column);
	
	public Object execute() throws DatabaseException;
	
}

   ```

   _**IMaximumClause**_: Exposes API's to provide condition on where clause to calculate maximum.
   ```java
public interface IMaxClause {

	public IMax equalTo(String value);

	public IMax notEqualTo(String value);
	
	public IMax greaterThan(String value);
	
	public IMax greaterThanEqual(String value);
	
	public IMax lessThan(String value);
	
	public IMax lessThanEqual(String value);
	
	public IMax between(String start, String end);
	
	public IMax like(String like);
	
	public IMax in(String...values);
	
}

   ```
   - <b>Example:</b> 
   ```java
	int maximum = 0;
	
	try {
		maximum = new Liquor().max()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	}
	 
   ```

## 2. Maximum API -  Web
   - 
   ```java
	this.max = function();
   ```
   Returns the minimum based on column name provided.
   
   _**IMax**_: Exposes API's to returns the maximum value of all values in the group. The maximum value is the value that would be returned last in an ORDER BY on the same column. Aggregate max() returns NULL if and only if there are no non-NULL values in the group.

   ```java
function IMax(select) {

    return {

        interfaceName : "IMax",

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

   _**IMaxClause**_: Exposes API's to provide condition on where clause to calculate maximum.
   ```java
function IMaxClause(clause) {

    return {

        interfaceName : "IMaxClause",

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
	var maximum = 0;
	
	try {
		maximum = new Liquor().max()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	}
		 
   ```   

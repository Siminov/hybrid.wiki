## 1. Sum API -  Native
   - 
   ```java
      public ISum count() throws DatabaseException;
   ```
   Returns the sum based on column name provided.
   
   _**ISum**_: Exposes API's to return sum of all non-NULL values in the group. If there are no non-NULL input rows then sum() returns NULL but total() returns 0.0. NULL is not normally a helpful result for the sum of no rows but the SQL standard requires it and most other SQL database engines implement sum() that way so SQLite does it in the same way in order to be compatible. The result of sum() is an integer value if all non-NULL inputs are integers. 

   ```java
public interface ISum {

	public ISumClause where(String column);
	
	public ISum whereClause(String whereClause);
	
	public ISumClause and(String column);
	
	public ISumClause or(String column);

	public ISum groupBy(String...columns);
	
	public ISumClause having(String column);

	public ISum havingClause(String havingClause);
	
	public ISum column(String column);
	
	public Object execute() throws DatabaseException;

}
   ```

   _**ISumClause**_: Exposes API's to provide condition on where clause to calculate sum.
   ```java
public interface ISumClause {

	public ISum equalTo(String value);

	public ISum notEqualTo(String value);
	
	public ISum greaterThan(String value);
	
	public ISum greaterThanEqual(String value);
	
	public ISum lessThan(String value);
	
	public ISum lessThanEqual(String value);
	
	public ISum between(String start, String end);
	
	public ISum like(String like);
	
	public ISum in(String...values);

}

   ```
   - <b>Example:</b> 
   ```java
	int sum = 0;
	
	try {
		sum = new Liquor().sum()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();

	} catch(DatabaseException de) {
		//Log it.
	}
   ```

## 2. Sum API -  Web
   - 
   ```java
	this.sum = function();
   ```
   Returns the sum based on column name provided.
   
   _**ISum**_: Exposes API's to return sum of all non-NULL values in the group. If there are no non-NULL input rows then sum() returns NULL but total() returns 0.0. NULL is not normally a helpful result for the sum of no rows but the SQL standard requires it and most other SQL database engines implement sum() that way so SQLite does it in the same way in order to be compatible. The result of sum() is an integer value if all non-NULL inputs are integers. 

   ```java
function ISum(select) {

    return {

        interfaceName : "ISum",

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

   _**ISumClause**_: Exposes API's to provide condition on where clause to calculate sum.
   ```java
function ISumClause(clause) {

    return {

        interfaceName : "ISumClause",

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
	var sum = 0;
	
	try {
		sum = new Liquor().sum()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();

	} catch(DatabaseException de) {
		//Log it.
	}
   ```   

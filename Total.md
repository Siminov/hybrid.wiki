## 1. Total API -  Native
   - 
   ```java
      public ITotal total() throws DatabaseException;
   ```
   Returns the total based on column name provided.
   
   _**ITotal**_:  Exposes API's to return total of all non-NULL values in the group. The non-standard total() function is provided as a convenient way to work around this design problem in the SQL language. The result of total() is always a floating point value.

   ```java
public interface ITotal {

	public ITotalClause where(String column);
	
	public ITotal whereClause(String whereClause);
	
	public ITotalClause and(String column);
	
	public ITotalClause or(String column);

	public ITotal groupBy(String...columns);
	
	public ITotalClause having(String column);

	public ITotal havingClause(String havingClause);
	
	public ITotal column(String column);
	
	public Object execute() throws DatabaseException;
	
}

   ```

   _**ITotalClause**_: Exposes API's to provide condition on where clause to calculate total.
   ```java
public interface ITotalClause {

	public ITotal equalTo(String value);

	public ITotal notEqualTo(String value);
	
	public ITotal greaterThan(String value);
	
	public ITotal greaterThanEqual(String value);
	
	public ITotal lessThan(String value);
	
	public ITotal lessThanEqual(String value);
	
	public ITotal between(String start, String end);
	
	public ITotal like(String like);
	
	public ITotal in(String...values);
	
}

   ```
   - <b>Example:</b> 
   ```java
	int total = 0;
	
	try {
		total = new Liquor().total()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	} 
   ```

## 2. Total API -  Web
   - 
   ```java
	this.total = function();
   ```
   Returns the total based on column name provided.
   
   _**ITotal**_: Exposes API's to return total of all non-NULL values in the group. The non-standard total() function is provided as a convenient way to work around this design problem in the SQL language. The result of total() is always a floating point value.

   ```java
function ITotal(select) {

    return {

        interfaceName : "ITotal",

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

   _**ITotalClause**_: Exposes API's to provide condition on where clause to calculate total.
   ```java
function ITotalClause(clause) {

    return {

        interfaceName : "ITotalClause",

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
	var total = 0;
	
	try {
		total = new Liquor().total()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	}	 
   ```   

## 1. Group Concat API -  Native
   - 
   ```java
      public IGroupConcat groupConcat() throws DatabaseException;
   ```
   Returns the group concat based on column name provided.
   
   _**IGroupConcat**_: Exposes API's to get group concat that returns a string which is the concatenation of all non-NULL values of X. If parameter Y is present then it is used as the separator between instances of X. A comma (",") is used as the separator if Y is omitted. The order of the concatenated elements is arbitrary.

   ```java
public interface IGroupConcat {

	public IGroupConcat delimiter(String delimiter);
	
	public IGroupConcatClause where(String column);
	
	public IGroupConcat whereClause(String whereClause);
	
	public IGroupConcatClause and(String column);
	
	public IGroupConcatClause or(String column);

	public IGroupConcat groupBy(String...columns);
	
	public IGroupConcatClause having(String column);

	public IGroupConcat havingClause(String havingClause);
	
	public IGroupConcat column(String column);
	
	public Object execute() throws DatabaseException;

}

   ```

   _**IGroupConcatClause**_: Exposes API's to provide condition on where clause to calculate group concat.
   ```java
public interface IGroupConcatClause {

	public IGroupConcat equalTo(String value);

	public IGroupConcat notEqualTo(String value);
	
	public IGroupConcat greaterThan(String value);
	
	public IGroupConcat greaterThanEqual(String value);
	
	public IGroupConcat lessThan(String value);
	
	public IGroupConcat lessThanEqual(String value);
	
	public IGroupConcat between(String start, String end);
	
	public IGroupConcat like(String like);
	
	public IGroupConcat in(String...values);

}
   ```
   - <b>Example:</b> 
   ```java
	int groupConcat = 0;
	
	try {
		groupConcat = new Liquor().groupConcat()
						.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
						.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
						.execute();
						
	} catch(DatabaseException de) {
		//Log it.
	}

   ```

## 2. Group Concat API -  Web
   - 
   ```java
	this.groupConcat = function();
   ```
   Returns the group concat based on column name provided.
   
   _**IGroupConcat**_: Exposes API's to get group concat that returns a string which is the concatenation of all non-NULL values of X. If parameter Y is present then it is used as the separator between instances of X. A comma (",") is used as the separator if Y is omitted. The order of the concatenated elements is arbitrary.

   ```java
function IGroupConcat(select) {

    return {

        interfaceName : "IGroupConcat",

        delimiter : select.delimiter,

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

   _**IGroupConcatClause**_: Exposes API's to provide condition on where clause to calculate group concat.
   ```java
function IGroupConcatClause(clause) {

    return {

        interfaceName : "IGroupConcatClause",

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
	var groupConcat = 0;
	
	try {
		groupConcat = new Liquor().groupConcat()
						.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
						.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
						.execute();
						
	} catch(DatabaseException de) {
		//Log it.
	}

   ```   

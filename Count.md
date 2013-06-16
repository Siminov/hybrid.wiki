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

	public ICount equalTo(String value);

	public ICount notEqualTo(String value);
	
	public ICount greaterThan(String value);
	
	public ICount greaterThanEqual(String value);
	
	public ICount lessThan(String value);
	
	public ICount lessThanEqual(String value);
	
	public ICount between(String start, String end);
	
	public ICount like(String like);
	
	public ICount in(String...values);

}

   ```
 
   - <b>Example:</b> Get count of liquors type equal to RUM.

   ```java
	int count = 0;
	
	try {
		count = new Liquor().count().
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	}
	 
   ```   

## 2. Count API -  Web
   - 
   ```java
	this.count = function();
   ```
   Returns the count of rows based on information provided.
   
   _**ICount**_: Exposes API's to get count of the number of times that X is not NULL in a group. The count(*) function (with no arguments) returns the total number of rows in the group.

   ```java
function ICount(select) {

    return {

        interfaceName : "ICount",

        distinct : select.distinct,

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

   _**ICountClause**_: Exposes API's to provide condition on where clause to calculate count.
   ```java
function ICountClause(clause) {

    return {

        interfaceName : "ICountClause",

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
 
   - <b>Example:</b> Get count of liquors type equal to RUM.

   ```java
	var count = 0;
	
	try {
		count = new Liquor().count().
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	}
	 
   ```   

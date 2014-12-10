## 1. Average API -  Native
   - 
   ```java
      public IAverage avg() throws DatabaseException;
   ```
   Returns the average based on column name provided.
   
   _**IAverage**_: Exposes API's to get average value of all non-NULL X within a group. String and BLOB values that do not look like numbers are interpreted as 0. The result of avg() is always a floating point value as long as at there is at least one non-NULL input even if all inputs are integers. The result of avg() is NULL if and only if there are no non-NULL inputs.

   ```java
public interface IAverage {

	public IAverageClause where(String column);
	
	public IAverage whereClause(String whereClause);
	
	public IAverageClause and(String column);
	
	public IAverageClause or(String column);

	public IAverage groupBy(String...columns);

	public IAverageClause having(String column);

	public IAverage havingClause(String havingClause);
	
	public IAverage column(String column);
	
	public Object execute() throws DatabaseException;

}
   ```

   _**IAverageClause**_: Exposes API's to provide condition on where clause to calculate average.
   ```java
public interface IAverageClause {

	public IAverage equalTo(String value);

	public IAverage notEqualTo(String value);
	
	public IAverage greaterThan(String value);
	
	public IAverage greaterThanEqual(String value);
	
	public IAverage lessThan(String value);
	
	public IAverage lessThanEqual(String value);
	
	public IAverage between(String start, String end);
	
	public IAverage like(String like);
	
	public IAverage in(String...values);

}

   ```
   - <b>Example:</b> 
   ```java
	int average = 0;
	
	try {
		average = new Liquor().avg()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();

	} catch(DatabaseException de) {
		//Log it.
	}
 
   ```

## 2. Average API -  Web
   - 
   ```java
	this.avg = function();
   ```
   Returns the average based on column name provided.
   
   _**IAverage**_: Exposes API's to get average value of all non-NULL X within a group. String and BLOB values that do not look like numbers are interpreted as 0. The result of avg() is always a floating point value as long as at there is at least one non-NULL input even if all inputs are integers. The result of avg() is NULL if and only if there are no non-NULL inputs.

   ```java
function IAverage(select) {

    return {

        interfaceName : "IAverage",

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

   _**IAverageClause**_: Exposes API's to provide condition on where clause to calculate average.
   ```java
function IAverageClause(clause) {

    return {

        interfaceName : "IAverageClause",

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
	var average = 0;
	
	try {
		average = new Liquor().avg()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();

	} catch(DatabaseException de) {
		//Log it.
	}
   ```   

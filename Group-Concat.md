## Group Concat

Exposes API's to get group concat that returns a string which is the concatenation of all non-NULL values of X. If parameter Y is present then it is used as the separator between instances of X. A comma (",") is used as the separator if Y is omitted. The order of the concatenated elements is arbitrary.


#### Android API: Group Concat

```java

    public IGroupConcat groupConcat() throws DatabaseException;

```

- _Android: IGroupConcat Interface_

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

- _Android: IGroupConcatClause Interface_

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

###### Android Sample: Group Concat 

```java

    int groupConcat = 0;
	
    try {
        groupConcat = new Liquor().groupConcat().column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE).where(Liquor.LIQUOR_TYPE).equalTo("RUM").execute();				
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Group Concat

```objective-c

    - (id<SICIGroupConcat>)groupConcat;

```

- _iOS: SICIGroupConcat Interface_

```objective-c

    @protocol SICIGroupConcat <NSObject>

    - (id<SICIGroupConcat>)delimiter:(NSString *)delimiter;

    - (id<SICIGroupConcatClause>)where:(NSString *)column;

    - (id<SICIGroupConcat>)where:(NSString *)whereClause;

    - (id<SICIGroupConcatClause>)and:(NSString *)column;

    - (id<SICIGroupConcatClause>)or:(NSString *)column;

    - (id<SICIGroupConcat>)groupBy:(NSArray *)columns;

    - (id<SICIGroupConcatClause>)having:(NSString *)column;

    - (id<SICIGroupConcat>)havingClause:(NSString *)havingClause;

    - (id<SICIGroupConcat>)column:(NSString *)column;

    - (id)execute;

    @end

```

- _iOS: SICIGroupConcatClause Interface_

```objective-c

    @protocol SICIGroupConcatClause <NSObject>

    - (id<SICIGroupConcat>)equalTo:(id)value;

    - (id<SICIGroupConcat>)notEqualTo:(id)value;

    - (id<SICIGroupConcat>)greaterThan:(id)value;

    - (id<SICIGroupConcat>)greaterThan:(id)value;

    - (id<SICIGroupConcat>)lessThan:(id)value;

    - (id<SICIGroupConcat>)lessThan:(id)value;

    - (id<SICIGroupConcat>)between:(id)start end:(id)end;

    - (id<SICIGroupConcat>)like:(id)like;

    - (id<SICIGroupConcat>)in:(id)values;

    @end

```

###### iOS Sample: Get Group Concat 

```objective-c

    NSString *groupConcat = 0;
	
    @try {
        groupConcat = [[[[[[[Liquor alloc] init] groupConcat] column:[Liquor COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE]] where:[Liquor LIQUOR_TYPE]] equalTo:@"RUM"] execute];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```

###### JavaScript API: Group Concat

```javascript

    this.groupConcat = function();

```

- _JavaScript: IGroupConcat Interface_

```javascript

    function IGroupConcat() {

        this.delimiter = function(delimiter);
	
        this.where = function(column);
	
        this.whereClause = function(whereClause);
	
        this.and = function(column);
	
        this.or = function(column);

        this.groupBy = function(columns);
	
        this.having = function(column);

        this.havingClause = function(havingClause);
	
        this.column = function(column);
	
        this.execute = function();

    }

```

- _JavaScript: IGroupConcatClause Interface_

```javascript

    function IGroupConcatClause() {

        this.equalTo = function(value);

        this.notEqualTo = function(value);
	
        this.greaterThan = function(value);
	
        this.greaterThanEqual = function(value);
	
        this.lessThan = function(value);
	
        this.lessThanEqual = function(value);
	
        this.between = function(start, end);
	
        this.like = function(like);
	
        this.in = function(values);

    }

```

###### JavaScript Sample: Get Group Concat 

```javascript

    var groupConcat = 0;
	
    try {
        groupConcat = new Liquor().groupConcat().column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE).where(Liquor.LIQUOR_TYPE).equalTo("RUM").execute();				
    } catch(DatabaseException de) {
		//Log it.
    }

```
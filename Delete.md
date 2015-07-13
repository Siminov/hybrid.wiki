## Delete

Database class provides following API's to delete tuples from table.

#### Android API: Delete

```java

    public IDelete delete() throws DatabaseException { }

```

- Android API: IDelete Interface

```java

    public interface IDelete {

        public IDeleteClause where(String column);
	
        public IDelete whereClause(String whereClause); 

        public IDeleteClause and(String column);
	
        public IDeleteClause or(String column);

        public Object execute() throws DatabaseException;

    }

```

- Android API: IDeleteClause Interface

```java

    public interface IDeleteClause {

        public IDelete equalTo(String value);

        public IDelete notEqualTo(String value);
	
        public IDelete greaterThan(String value);
	
        public IDelete greaterThanEqual(String value);
	
        public IDelete lessThan(String value);
	
        public IDelete lessThanEqual(String value);
	
        public IDelete between(String start, String end);
	
        public IDelete like(String like);
	
        public IDelete in(String...values);

    }

```

###### Android Sample: Delete 

```java

    Liquor liquor = new Liquor();
    liquor.delete().execute();

```

#### iOS API: Delete

```objective-c

    - (id<SICIDelete>)delete { }

```

- iOS API: SICIDelete

```objective-c

    @protocol SICIDelete <NSObject>

    - (id<SICIDeleteClause>)where:(NSString *)column;

    - (id<SICIDelete>)whereClause:(NSString *)whereClause;

    - (id<SICIDeleteClause>)and:(NSString *)column;
 
    - (id<SICIDeleteClause>)or:(NSString *)column;

    - (id)execute;

    @end

```

- iOS API: SICIDeleteClause

```objective-c

    @protocol SICIDeleteClause <NSObject>

    - (id<SICIDelete>)equalTo:(id)value;

    - (id<SICIDelete>)notEqualTo:(id)value;

    - (id<SICIDelete>)greaterThan:(id)value;

    - (id<SICIDelete>)greaterThan:(id)value;
 
    - (id<SICIDelete>)lessThan:(id)value;

    - (id<SICIDelete>)lessThanEqual:(id)value;

    - (id<SICIDelete>)between:(id)start end:(id)end;

    - (id<SICIDelete>)like:(id)like;

    - (id<SICIDelete>)in:(id)values;

    @end

```

###### iOS Sample: Delete

```objective-c

    Liquor *liquor = [[Liquor alloc] init];
    [[liquor delete] execute];

```


#### Windows API: Delete

```c#

    public IDelete Delete() throws DatabaseException { }

```

- Windows API: IDelete Interface

```c#

    public interface IDelete {

        public IDeleteClause Where(String column);
	
        public IDelete WhereClause(String whereClause); 

        public IDeleteClause And(String column);
	
        public IDeleteClause Or(String column);

        public Object Execute() throws DatabaseException;

    }

```

- Windows API: IDeleteClause Interface

```c#

    public interface IDeleteClause {

        public IDelete EqualTo(String value);

        public IDelete NotEqualTo(String value);
	
        public IDelete GreaterThan(String value);
	
        public IDelete GreaterThanEqual(String value);
	
        public IDelete LessThan(String value);
	
        public IDelete LessThanEqual(String value);
	
        public IDelete Between(String start, String end);
	
        public IDelete Like(String like);
	
        public IDelete In(String[] values);

    }

```

###### Windows Sample: Delete 

```c#

    Liquor liquor = new Liquor();
    liquor.Delete().Execute();

```

## JavaScript API: Delete

```javascript

    this.delete = function() { }

```

- JavaScript API: IDelete

```javascript

    function IDelete() {

        this.where = function(column) {};
	
        this.whereClause = function(whereClause) {}; 

        this.and = function(column) {};
	
        this.or = function(column) {};

        this.execute = function() {};

    }
```

- JavaScript API: IDeleteClause

```javascript

    function IDeleteClause() {

        this.equalTo = function(value) {};

        this.notEqualTo = function(value) {};
	
        this.greaterThan = function(value) {};
	
        this.greaterThanEqual = function(value) {};
	
        this.lessThan = function(value) {};
	
        this.lessThanEqual = function(value) {};
	
        this.between = function(start, end) {};
	
        this.like = function(like) {};
	
        this.in = function(values) {};

    }

```

###### JavaScript Sample: Delete 

```c#

    var liquor = new Liquor();
    liquor.delete().execute();

```
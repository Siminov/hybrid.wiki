## Get Column Values

#### Android API: Get Column Values

```java

    public final Map<String, Object> getColumnValues() throws DatabaseException;

```

- _Android Sample: Get Column Values_

```java

    Map<String, Object> values = null;
    try {
        values = new Liquor().getColumnValues();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Column Values

```objective-c

    - (NSMutableDictionary *)getColumnValues;

```

- _iOS Sample: Get Column Values_

```objective-c

    NSMutableDictionary *values = nil;
    @try {
        values = [[[Liquor alloc] init] getColumnValues];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```


#### JavaScript API: Get Column Values

```javascript

    this.getColumnValues = function();

```

- _JavaScript Sample: Get Column Values_

```javascript

    var values = null;
    try {
        values = new Liquor().getColumnValues();
    } catch(DatabaseException de) {
		//Log it.
    }

```
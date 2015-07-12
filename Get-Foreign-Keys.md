## Get Foreign Keys

#### Android API: Get Foreign Keys

```java

    public final Iterator<String> getForeignKeys() throws DatabaseException;

```

- _Android Sample: Get Foreign Keys_

```java

    Iterator<String> foreignKeys = null;
    try {
        foreignKeys = new Liquor().getForeignKeys();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Foreign Keys

```objective-c

    - (NSArray *)getForeignKeys;

```

- _iOS Sample: Get Foreign Keys_

```objective-c

    NSArray *foreignKeys = nil;
    @try {
        foreignKeys = [[[Liquor alloc] init] getForeignKeys];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```

#### JavaScript API: Get Foreign Keys

```javascript

    this.getForeignKeys = function();

```

- _JavaScript Sample: Get Foreign Keys_

```javascript

    var foreignKeys = null;
    try {
        foreignKeys = new Liquor().getForeignKeys();
    } catch(DatabaseException de) {
		//Log it.
    }

```
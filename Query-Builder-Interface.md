Exposes API's to build database queries.

#### Android API: Query Builder Interface

```java

    public interface IQueryBuilder {

        public String formTableInfoQuery(final Map<String, Object> parameters);

        public String formFetchDatabaseVersionQuery(final Map<String, Object> parameters);
	
        public String formUpdateDatabaseVersionQuery(final Map<String, Object> parameters);
	
        public String formAlterAddColumnQuery(final Map<String, Object> parameters);

        public String formTableNames(final Map<String, Object> parameters);
	
        public String formCreateTableQuery(final Map<String, Object> parameters);

        public String formCreateIndexQuery(final Map<String, Object> parameters);
	
        public String formDropTableQuery(final Map<String, Object> parameters);
	
        public String formDropIndexQuery(final Map<String, Object> parameters);
	
        public String formSelectQuery(final Map<String, Object> parameters);

        public String formSaveBindQuery(final Map<String, Object> parameters);
	
        public String formUpdateBindQuery(final Map<String, Object> parameters);
	
        public String formDeleteQuery(final Map<String, Object> parameters);
	
        public String formCountQuery(final Map<String, Object> parameters);
	
        public String formAvgQuery(final Map<String, Object> parameters);
	
        public String formSumQuery(final Map<String, Object> parameters);
	
        public String formTotalQuery(final Map<String, Object> parameters);

        public String formMaxQuery(final Map<String, Object> parameters);
	
        public String formMinQuery(final Map<String, Object> parameters);
	
        public String formGroupConcatQuery(final Map<String, Object> parameters);
	
        public String formForeignKeyQuery(final Map<String, Object> parameters);
    }

```

#### iOS API: Query Builder Interface

```objective-c

    @protocol SICIQueryBuilder <NSObject>

    - (NSString *)formTableInfoQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formFetchDatabaseVersionQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formUpdateDatabaseVersionQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formAlterAddColumnQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formTableNames:(NSMutableDictionary* const)parameters;

    - (NSString *)formCreateTableQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formCreateIndexQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formDropTableQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formDropIndexQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formSelectQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formSaveBindQuery:(NSMutableDictionary* const)parameters;
   
    - (NSString *)formUpdateBindQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formDeleteQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formCountQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formAvgQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formSumQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formTotalQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formMaxQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formMinQuery:(NSMutableDictionary* const)parameters;
  
    - (NSString *)formGroupConcatQuery:(NSMutableDictionary* const)parameters;

    - (NSString *)formForeignKeyQuery:(NSMutableDictionary* const)parameters;

    @end

```

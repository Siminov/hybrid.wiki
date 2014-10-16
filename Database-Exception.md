This is general exception, which is thrown through Siminov database API's, if any exception occur which doing any database operations.

<b>Database Exception - Native</b>

```java
public class DatabaseException extends RuntimeException {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
        public void setMethodName(String methodName) { }

	public String getMessage() { }
	public void setMessage(String message) { }
 
}
```


<b>Database Exception - Web</b>

```javascript
function DatabaseException(className, methodName, message) {

    this.getClassName = function() { }

    this.setClassName = function(className) { }

    this.getMethodName = function() { }

    this.setMethodName = function(className) { }

    this.getMessage = function() { }

    this.setMessage = function(message) { }

}
```
It exposes APIs to Get and Set connection exception information.

* Connection Exception - Native
```java
public class ConnectionException extends SiminovException {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
	public void setMethodName(String methodName) { }

	public String getMessage() { }
        public void setMessage(String message) { }

}
```

* Connection Exception - Web

```javascript

function ConnectionException(className, methodName, message) {
	
	this.getClassName = function() { }
	
	this.setClassName = function(className) { }
	
	this.getMethodName = function() { }
	
	this.setMethodName = function(className) { }

	this.getMessage = function() { }
	
	this.setMessage = function(message) { }
	
}

```
It exposes APIs to Get and Set service exception information.

* Service Exception - Native
```java
public class ServiceException extends SiminovException {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
	public void setMethodName(String methodName) { }

	public String getMessage() { }
        public void setMessage(String message) { }

}
```

* Service Exception - Web

```javascript

function ServiceException(className, methodName, message) {
	
	this.getClassName = function() { }
	
	this.setClassName = function(className) { }
	
	this.getMethodName = function() { }
	
	this.setMethodName = function(className) { }

	this.getMessage = function() { }
	
	this.setMessage = function(message) { }
	
}

```
It exposes APIs to Get and Set sync exception information.

* Sync Exception - Native
```java
public class SyncException extends SiminovException {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
	public void setMethodName(String methodName) { }

	public String getMessage() { }
        public void setMessage(String message) { }

}
```

* Sync Exception - Web

```javascript

function SyncException(className, methodName, message) {
	
	this.getClassName = function() { }
	
	this.setClassName = function(className) { }
	
	this.getMethodName = function() { }
	
	this.setMethodName = function(className) { }

	this.getMessage = function() { }
	
	this.setMessage = function(message) { }
	
}

```
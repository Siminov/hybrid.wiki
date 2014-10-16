It exposes APIs to Get and Set notification exception information.

* Notification Exception - Native
```java
public class NotificationException extends Exception {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
	public void setMethodName(String methodName) { }

	public String getMessage() { }
        public void setMessage(String message) { }

}
```

* Notification Exception - Web

```javascript

function NotificationException(className, methodName, message) {
	
	this.getClassName = function() { }
	
	this.setClassName = function(className) { }
	
	this.getMethodName = function() { }
	
	this.setMethodName = function(className) { }

	this.getMessage = function() { }
	
	this.setMessage = function(message) { }
	
}

```
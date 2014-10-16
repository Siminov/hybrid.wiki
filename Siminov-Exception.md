This is a general exception, which is thrown through basic Siminov API, if any exception occur while performing any tasks.


* <b>Siminov Exception - Native</b>

```java
public class SiminovException extends Exception {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
	public void setMethodName(String methodName) { }

	public String getMessage() { }
        public void setMessage(String message) { }

}
```


* <b>Siminov Exception - Web</b>

```javascript
function SiminovException(className, methodName, message) {

    this.getClassName = function() { }

    this.setClassName = function(className) { }

    this.getMethodName = function() { }

    this.setMethodName = function(className) { }

    this.getMessage = function() { }

    this.setMessage = function(message) { }

}
```
This is run-time exception, which is thrown if any exception occur at time of initialization of Siminov.

* <b>Deployment Exception - Native</b>

```java
public class DeploymentException extends RuntimeException {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
        public void setMethodName(String methodName) { }

	public String getMessage() { }
	public void setMessage(String message) { }
 
}
```


* <b>Deployment Exception - Web</b>

```javascript
function DeploymentException(className, methodName, message) {

    this.getClassName = function() { }

    this.setClassName = function(className) { }

    this.getMethodName = function() { }

    this.setMethodName = function(className) { }

    this.getMessage = function() { }

    this.setMessage = function(message) { }

}
```
It exposes APIs to Get and Set connection exception information.

* Connection Exception - Native
```java
public class ConnectionException extends Exception {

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

function ConnectionException() {

}

```
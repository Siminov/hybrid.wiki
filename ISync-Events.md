Siminov Framework provides few event notifiers which gets triggered based on particular action. Application have to provide implementation for these event notifiers and register them with Siminov.

> <b>Note</b>
> - If you use Siminov Hybrid Framework it is mandatory to register for Events.
> - If you use only Siminov Native ORM Framework it is not mandatory to register for events.
<br>
> - <b>Event Handler:</b> It can be define in both Native and Web.
> - <b>Native Event Handler:</b> If you want to handle Event in Native then define Event Handler using Java. Specify full Java class path and name in ApplicationDescriptor.si.xml.
> - <b>Web Event Handler:</b> If you want to handle Event in Web then define Event Handler using JavaScript. Specify only JavaScript Function name in ApplicationDescriptor.si.xml.
> - <b>Both (Native/Web) Event Handler:</b> If you want to handle Event in both Native and Web then define Event Handler in both Java and JavaScript. Specify full Java class path and name in ApplicationDescriptor.si.xml, no need to define for JavaScript because Siminov will automatically accume same name for it.

***
<b>ISync</b> is a event handler which automatically gets triggered when action happen with sync. Application have to provide implementation for <i>ISync</i> event notifier and register them with siminov.

```xml

public interface ISyncEvents {

	public void onStart(ISyncRequest syncRequest);

	
	public void onQueue(ISyncRequest syncRequest);

	
	public void onFinish(ISyncRequest syncRequest);

	
	public void onTerminate(ISyncRequest syncRequest);
}

```

###### On Start - (onStart): 
This method is called then a Sync is started. In this you can initialize resources related to Sync. Once OnStart has finished, Connect will call OnQueue.

###### On Queue - (onQueue):
This method is called then the Sync request is added to the Queue.


###### On Finish - (onFinish):
This method is called then Sync request completes its all synchronization data with web service.


###### On Terminate - (onTerminate):
This method is called if there is any error/exception while synchronizing data with web service.

<p>
* <b>ISync Native Event Handler</b>:

```java
public class SyncEventHandler implements ISyncEvents {

	public void onStart(ISyncRequest syncRequest) {
		//On Start
	}

	public void onQueue(ISyncRequest syncRequest) {
		//On Queue
	}

	public void onFinish(ISyncRequest syncRequest) {
		//On Finish
	}

	public void onTerminate(ISyncRequest syncRequest) {
		//On Terminate
	}
}

```

<p>
* <b>ISync Web Event Handler</b>

```java
function SyncEventHandler() {

	this.onStart = function(syncRequest) {
		//On Start
	}

	this.onQueue = function(syncRequest) {
		//On Queue
	}

	this.onFinish = function(syncRequest) {
		//On Finish
	}

	this.onTerminate = function(syncRequest) {
		//On Terminate
	}
}

```

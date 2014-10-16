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
<b>INotification</b> It contain events associated with notification.

```java
public interface INotificationEvents {

	public void onRegistration(IRegistration registration);

	public void onUnregistration(IRegistration registration);

	public void onNotification(IMessage message);
	
	public void onError(NotificationException notificationException);
}

```

###### On Registration - onRegistration():
This is the first method to be called when application is successfully registered with push notification platform service.

###### On Unregistration - OnUnregistration():
This method is called when application get unregistered on the push notification platform.

###### On Notification - OnNotification():
This method is called when application gets any message/notification from server.

###### On Error - OnError():
This method is called if there is any error in process of registration/notification.


* <b>INotification Native Event Handler</b>

```java
public class NotificationEventHandler implements INotificationEvents {

	public void onRegistration(IRegistration registration) {
		//On Registration
	}

	public void onUnregistration(IRegistration registration) {
		//On Unregistration
	}

	public void onNotification(IMessage message) {
		//On Notification
	}

	public void onError(NotificationException notificationException) {
		//On Error
	}
}

```

* <b>INotification Web Event Handler</b>

```java
function NotificationEventHandler() {

	this.onRegistration = function(registration) {
		//On Registration
	}

	this.onUnregistration = function(registration) {
		//On Unregistration
	}

	this.onNotification = function(message) {
		//On Notification
	}

	this.onError = function(notificationException) {
		//On Error
	}
}

```



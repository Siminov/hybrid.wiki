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
<b>ISiminov</b>: It provide API's related to life cycle of Siminov Framework

```java
public interface ISiminovEvents {

	public void onFirstTimeSiminovInitialized();

	public void onSiminovInitialized();

	public void onSiminovStopped();
}
```

###### 1. On First Time Siminov Initialized - onFirstTimSiminovInitialized()
It is triggered when siminov is initialized for first time. In this you can perform tasks which are related to initialization of things only first time of application starts.

- Example: Preparing initial data for application, which is required by application in its life
time, Since it is to be done only once, therefore we will use <i>onFirstTimeSiminovInitialized</i> API.

```java
public void onFirstTimeSiminovInitialized() {
	new DatabaseUtils().prepareData();
}
```

> <b>Note</b>
> - This API will be triggered only once when siminov is initialized first time.


###### 2. On Siminov Initialized - onSiminovInitialized()
It is triggered whenever siminov is initialized.

> <b>Note</b>
> - This doesn't gets triggered when siminov is first time initialized, instead of this <i>onFirstTimeSiminovInitialized</i> API will be triggered.


###### 3. On Siminov Stopped - onSiminovStopped()
It is triggered when siminov is shutdown.

#### Example: Siminov Hybrid Template Application - ISiminov Native Event Handler

```java

public class SiminovEventHandler implements ISiminovEvents {

	public void onFirstTimeSiminovInitialized() {
		//On First Time Siminov Initialized.
	}

	public void onSiminovInitialized() {
		//On Siminov Initialized.
	}

	public void onSiminovStopped() {
		//On Siminov Stopped.
	}

}
```

####Example: Siminov Hybrid Template Application - ISiminov Web Event Handler

```javascript
function SiminovEventHandler() {

    this.onFirstTimeSiminovInitialized = function() {
		//On First Time Siminov Initialized.
    }


    this.onSiminovInitialized = function() {
		//On Siminov Initialized.
    }


    this.onSiminovStopped = function() {
        //On Siminov Stopped.
    }

}

```
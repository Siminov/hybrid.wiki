Siminov Framework provides few event notifiers which gets triggered based on particular action. Application have to provide implementation for these event notifiers and register them with Siminov.

> <b>Note</b>
> - If you use Siminov Hybrid Framework it is mandatory to register for Events.
> - If you use only Siminov Native ORM Framework it is not mandatory to register for events.
<br>

> <b>Note</b>
> - <b>Event Handler:</b> It can be define in both Native and Web.
> - <b>Native Event Handler:</b> If you want to handle Event in Native then define Event Handler using Java. Specify full Java class path and name in ApplicationDescriptor.si.xml.
> - <b>Web Event Handler:</b> If you want to handle Event in Web then define Event Handler using JavaScript. Specify only JavaScript Function name in ApplicationDescriptor.si.xml.
> - <b>Both (Native/Web) Event Handler:</b> If you want to handle Event in both Native and Web then define Event Handler in both Java and JavaScript. Specify full Java class path and name in ApplicationDescriptor.si.xml, no need to define for JavaScript because Siminov will automatically accume same name for it.


##ISiminov Event
<b>ISiminov</b> is a event handler which automatically gets triggered when action happen in framework. Application have to provide implementation for <i>ISiminov</i> event notifier and register them with siminov.

```java
public interface ISiminovEvents {

	public void firstTimeSiminovInitialized();

	public void siminovInitialized();

	public void siminovStopped();
}
```

###### 1. First Time Siminov Initialized - firstTimSiminovInitialized()
It is triggered when siminov is initialized for first time. In this you can perform tasks which are related to initialization of things only first time of application starts.

- Example: Preparing initial data for application, which is required by application in its life
time, Since it is to be done only once, therefore we will use <i>firstTimeSiminovInitialized</i> API.

```java
public void firstTimeSiminovInitialized() {
	new DatabaseUtils().prepareData();
}
```

> <b>Note</b>
> - This API will be triggered only once when siminov is initialized first time.


###### 2. Siminov Initialized - siminovInitialized()
It is triggered whenever siminov is initialized.

> <b>Note</b>
> - This doesn't gets triggered when siminov is first time initialized, instead of this <i>firstTimeSiminovInitialized</i> API will be triggered.


###### 3. Siminov Stopped - siminovStopped()
It is triggered when siminov is shutdown.

## Example: Siminov Template Application - ISiminov Event Handler

![Example: Siminov Template Application - ISiminov Event Handler] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/isiminov_application_template_example.png "Example: Siminov Template Application - ISiminov Event Handler")
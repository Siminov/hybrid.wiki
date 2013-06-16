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
<b>IDatabase</b>: It provide API's related to database operations.

```java
public interface IDatabaseEvents {

	public void databaseCreated(final DatabaseDescriptor databaseDescriptor);

	public void databaseDropped(final DatabaseDescriptor databaseDescriptor);


	public void tableCreated(final DatabaseMappingDescriptor databaseMapping);

	public void tableDropped(final DatabaseMappingDescriptor databaseMapping);


	public void indexCreated(final DatabaseMappingDescriptor databaseMapping, Index index);

	public void indexDropped(final DatabaseMappingDescriptor databaseMapping, Index index);
	
}
```


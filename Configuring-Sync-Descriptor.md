Sync Descriptor is the one which define synchronization of data through service.


```xml
				<!-- Design of Sync Descriptor -->
<sync-descriptor>
            
		<!-- Mandatory Field -->
	<property name="name">name_of_sync_handler</property>
			
		<!-- Optional Field -->
	<property name="sync_interval">sync_interval_in_millisecond</property>
     				
		<!-- Optional Field -->
			<!-- Default: SCREEN -->
	<property name="type">INTERVAL|SCREEN|INTERVAL-SCREEN</property>
			
	<!-- Service Descriptors -->
		<!-- Service Descriptor -->
	<service-descriptors>
     		    
	    <service-

descriptor>name_of_service_descriptor.name_of_api</service-descriptor>
     		    
	</service-descriptors>

</sync-descriptor>

```

<p>
<b>Example</b>: SyncDescriptor.si.xml file of siminov connect template.

```xml


<sync-descriptor>
	<property name="name">SYNC-LIQUORS</property>
	<property name="interval">5000</property>
	
	<service-descriptors>
	    <service-descriptor>SIMINOV-HYBRID-LIQUORS-SERVICE.GET-LIQUORS</service-descriptor>
	</service-descriptors>
</sync-descriptor>

```

> <b>Note</b>: Application Developer can provide their own properties also, and by using following API's they can use properties.
> - <b>Get Properties - getProperties():</b> It will return all properties associated with Application Descriptor.
> - <b>Get Property - getProperty(Name of Property):</b> It will return property value associated with property name provided.
> - <b>Contains Property - containsProperty(Name of Property):</b> It will return TRUE/FALSE whether property exists or not.
> - <b>Add Property - addProperty(Name of Property, Value of Property ):</b> It will add new property to the  collection of Application Descriptor properties.
> - <b>Remove Property - removeProperty(Name of Property):</b> It will remove property from Application Descriptor properties based on name provided.

## Sync Descriptor Elements

- _**name**_*: Name of Sync Descriptor. It is mandatory property.

- _**sync_interval**_: Sync Interval related to Sync. It is optional property.

- _**type**_: INTERVAL|SCREEN|INTERVAL-SCREEN. Type of Sync. It is optional property.

- _**Services**_: Name of services include under the Sync Descriptor.

###### <b>Services</b>: Name of services include under the Sync Descriptor.

> <b>Note</b>
> - Name of the service descriptor.
> - Name of the API needed for sync in Service Descriptor.
> - Put (dot). between service name and api name.

## Example: Siminov Hybrid Template Application - Application Descriptor

![Siminov Hybrid Template Application] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_hybrid_template_sync_descriptor_path_example.png "Siminov Hybrid Template Application")






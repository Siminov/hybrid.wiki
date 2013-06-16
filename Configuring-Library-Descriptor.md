Library Descriptor is the one who defines the properties of library.

```xml
				<!-- Design Of LibraryDescriptor.si.xml -->

<library>

        <!-- General Library Properties -->
    		<!-- Mandatory Field -->
	<property name="name">name_of_library</property>
	
		<!-- Optional Field -->
	<property name="description">description_of_library</property>

	
	
	<!-- Database Mapping Descriptor Paths Needed Under This Library Descriptor -->	
		<!-- Optional Field -->
	<database-mappings>
		<database-mapping path="full_path_of_database_mapping_descriptor_file" />
	</database-mappings>

	<!-- Hybrid Adapters Needed Under This Library Descriptor -->
		
	<!-- Optional Field -->
		<!-- Hybrid Adapters -->
	<adapters>
	    <adapter path="full_path_of_hybrid_adapter_file"></adapter>
	</adapters>
	 
</library>

```


```xml
		<!-- Example: LibraryDescriptor.si.xml Of Siminov ORM Template -->

<library>

	<property name="name">SIMINOV LIBRARY TEMPLATE</property>
	<property name="description">Siminov Library Template</property>

	<!-- Database Mappings -->
	<database-mappings>
		<database-mapping path="Credential.si.xml" />
	</database-mappings>
	 
</library>

```

> <b>Note</b>: Application Developer can provide their own properties also, and by using following API's they can use properties.
> - <b>Get Properties - getProperties():</b> It will return all properties associated with Library Descriptor.
> - <b>Get Property - getProperty(Name of Property):</b> It will return property value associated with property name provided.
> - <b>Contains Property - containsProperty(Name of Property):</b> It will return TRUE/FALSE whether property exists or not.
> - <b>Add Property - addProperty(Name of Property, Value of Property ):</b> It will add new property to the  collection of Library Descriptor properties.
> - <b>Remove Property - removeProperty(Name of Property):</b> It will remove property from Library Descriptor properties based on name provided.


## Library Descriptor Elements

###### 1. General Properties About Library

- _**name**_*: Name of library. It is mandatory field.

- _**descriptor**_: Description of library. It is optional field.

###### 2. Database Mapping Paths Needed Under This Database Descriptor.

> <b>Note</b>
> - Provide full database mapping descriptor file path if you have used xml format to define ORM.
> - Provide full class path of database mapping descriptor POJO class if you have used annotation to define ORM.

###### 3. Hybrid Adapter Paths Needed Under This Database Descriptor.

> <b>Note</b>
> - Provide full hybrid adapter file path.

###### 4. Important Points About Library Descriptor
> <b>Note</b>
> - Library descriptor file name should be same as LibraryDescriptor.si.xml.
> - It should always be in root package specified in DatabaseDescriptor.si.xml file.

## Example: Siminov Hybrid Template Application - Library Descriptor

![Siminov Hybrid Template Application] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_library_template_path_example.png "Siminov Hybrid Template Application")
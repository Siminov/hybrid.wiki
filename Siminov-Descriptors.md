![Siminov Descriptors] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_descriptors.png "Siminov Descriptors")

Siminov Framework works based on a set of defined descriptors which can be broadly classified as 
- _**Application Descriptor - ApplicationDescriptor.si.xml**_: Application Descriptor is the one who connects application to Siminov Framework. It provide basic information about application, which defines the behavior of application.

- _**Database Descriptor - DatabaseDescriptor.si.xml**_: Database Descriptor is the one who defines the schema of database.

- _**Library Descriptor - LibraryDescriptor.si.xml**_: Library Descriptor is the one who defines the properties of library.

- _**Database Mapping Descriptor - DatabaseMappingDescriptor.si.xml**_: Database Mapping Descriptor is one which does ORM, it maps POJO class to database table.

- _**Hybrid Descriptor - HybridDescriptor.si.xml**_: Hybrid Descriptor is one which describes properties required to map Web To Native and vice-versa. It is optional descriptor.

All these descriptor should be placed in application assets folder.

***

![Siminov Hybrid Template Application] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/application_assests_structure.png "Siminov Hybrid Template Application")

***

> Note:
- 1. All descriptor file name should end with <b>si.xml</b>
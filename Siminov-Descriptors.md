![Siminov Descriptors] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/descriptors.android.png "Siminov Descriptors")

Siminov Framework works based on a set of defined descriptors which can be broadly classified as

- _**Application Descriptor - ApplicationDescriptor.xml**_: Application Descriptor is the one who connects application to Siminov Framework. It provide basic information about application, which defines the behavior of application.

- _**Database Descriptor - DatabaseDescriptor.xml**_: Database Descriptor is the one who defines the schema of database.

- _**Library Descriptor - LibraryDescriptor.xml**_: Library Descriptor is the one who defines the properties of library.

- _**Entity Descriptor - EntityDescriptor.xml**_: Entity Descriptor is one which does ORM, it maps class to database table.

- _**Service Descriptor - ServiceDescriptor.xml**_: Service Descrptor is one which define the structure of your RESTful Web Service API.

- _**Sync Descriptor - SyncDescriptor.xml**_: Sync Descriptor is the one which define synchronization of data through service.

- _**Adapter Descriptor - AdapterDescriptor.xml**_: Adapter Descriptor is one which describes properties required to map Hybrid To Native and vice-versa. It is optional descriptor.


> Note:
>
> - All descriptor file name should end with **.xml**
# Siminov Hybrid - Wiki 

> A hybrid application, by definition is derived from a combination of technologies, approaches or elements of different kinds. With respect to mobile applications, a hybrid application leverages best of both native and mobile web technologies. 

> In hybrid environment, it is very difficult to handle database and web service calls. Siminov makes application developer life easy by mapping JavaScript/Java objects to relational database and handling all web service calls using the native container capability.

> Siminov can be used with <b>PhoneGap</b>. It enables application developers to build applications for mobile devices using JavaScript, HTML5 and CSS3, instead of device-specific languages such as Java.

> Siminov not only takes care of the mapping from JavsScript/Java classes to database tables (and from JavaScript/Java data types to SQL data types), but also provides data query and retrieval facilities. It can significantly reduce development time otherwise spent with manual data handling in SQLite. Siminov design goal is to relieve the developer from 99% of common data persistence-related programming tasks by eliminating the need for manual, hand-crafted data processing using SQLite. However, unlike many other persistence solutions, Siminov does not hide the power of SQLite from you and guarantees that your investment in relational technology and knowledge is as valid as always.

> - [Preface] (https://github.com/Siminov/android-hybrid/wiki/Preface)
> - [About] (https://github.com/Siminov/android-hybrid/wiki/About)
> - [Obtaining] (http://github.com/Siminov/android-hybrid/wiki/Obtaining)

## 1. Project Setup

* [Siminov Native ORM] (https://github.com/Siminov/android-hybrid/wiki/Setting-Up:-Siminov-Native-ORM)
* [Siminov Native Connect] (http://github.com/Siminov/android-connect/wiki/Setting-Up:-Siminov-Native-Connect)
* [Siminov Hybrid] (http://github.com/Siminov/android-hybrid/wiki/Setting-Up:-Siminov-Hybrid-ORM)

## 2. Configuring Application

- [Siminov Descriptors] (https://github.com/Siminov/android-hybrid/wiki/Siminov-Descriptors)
- [Configuring Application Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Application-Descriptor)
- [Configuring DatabaseDescriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Database-Descriptor)
- [Configuring Database Mapping Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Database-Mapping-Descriptor)
- [Configuring Library Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Library-Descriptor)
- [Configuring Service Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Service-Descriptor)
- [Configuring Sync Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Sync-Descriptor)
- [Configuring Adapter Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Adapter-Descriptor)



## 3. Siminov Initialization

- [Siminov Native ORM Framework] (https://github.com/Siminov/android-hybrid/wiki/Siminov-Native-ORM-Framework-Initialization)
- [Siminov Native Connect Framework] (https://github.com/Siminov/android-hybrid/wiki/Siminov-Connect-Framework-Initialization)
- [Siminov Hybrid Framework] (https://github.com/Siminov/android-hybrid/wiki/Siminov-Hybrid-Framework-Initialization)
- [Handling Multiple Schema's] (https://github.com/Siminov/android-hybrid/wiki/Handling-Multiple-Schema's)


## 4. Event Notifiers

- [ISiminov Events] (https://github.com/Siminov/android-hybrid/wiki/ISiminov-Events)
- [IDatabase Events] (https://github.com/Siminov/android-hybrid/wiki/IDatabase-Events)
- [ISync Events] (https://github.com/Siminov/android-hybrid/wiki/ISync-Events)
- [INotification Events] (https://github.com/Siminov/android-hybrid/wiki/INotification-Events)


## 5. Database API's

#### 5.1 Data Types
- [Java - SQLite] (https://github.com/Siminov/android-hybrid/wiki/Data-Types)
- [JavaScript - SQLite] (http://github.com/Siminov/android-hybrid/wiki/Data-Types)

#### 5.2 Basic Database APS's
- [Create Database] (https://github.com/Siminov/android-hybrid/wiki/Create-Database)
- [Drop Database] (https://github.com/Siminov/android-hybrid/wiki/Drop-Database)
- [Create Table] (https://github.com/Siminov/android-hybrid/wiki/Create-Table)
- [Drop Table] (https://github.com/Siminov/android-hybrid/wiki/Drop-Table)
- [Create Index] (https://github.com/Siminov/android-hybrid/wiki/Create-Index)
- [Drop Index] (https://github.com/Siminov/android-hybrid/wiki/Drop-Index)
- [Select] (https://github.com/Siminov/android-hybrid/wiki/Select)
- [Save] (https://github.com/Siminov/android-hybrid/wiki/Save)
- [Update] (https://github.com/Siminov/android-hybrid/wiki/Update)
- [Save Or Update] (https://github.com/Siminov/android-hybrid/wiki/Save-Or-Update)
- [Delete] (https://github.com/Siminov/android-hybrid/wiki/Delete)

#### 5.3 Database Utils API's
- [Get Database Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Get-Database-Descriptor)
- [Get Database Mapping Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Get-Database-Mapping-Descriptor)
- [Get Table Name] (https://github.com/Siminov/android-hybrid/wiki/Get-Table-Name)
- [Get Column Names] (https://github.com/Siminov/android-hybrid/wiki/Get-Column-Names)
- [Get Column Values] (https://github.com/Siminov/android-hybrid/wiki/Get-Column-Values)
- [Get Column Types] (https://github.com/Siminov/android-hybrid/wiki/Get-Column-Types)
- [Get Primary Keys] (https://github.com/Siminov/android-hybrid/wiki/Get-Primary-Keys)
- [Get Mandatory Fields] (https://github.com/Siminov/android-hybrid/wiki/Get-Mandatory-Fields)
- [Get Unique Fields] (https://github.com/Siminov/android-hybrid/wiki/Get-Unique-Fields)
- [Get Foreign Keys] (https://github.com/Siminov/android-hybrid/wiki/Get-Foreign-Keys)

#### 5.4 Database Aggregation API's
- [Count] (https://github.com/Siminov/android-hybrid/wiki/Count)
- [Average] (https://github.com/Siminov/android-hybrid/wiki/Average)
- [Sum] (https://github.com/Siminov/android-hybrid/wiki/Sum)
- [Total] (https://github.com/Siminov/android-hybrid/wiki/Total)
- [Minimum] (https://github.com/Siminov/android-hybrid/wiki/Minimum)
- [Maximum] (https://github.com/Siminov/android-hybrid/wiki/Maximum)
- [Group Concat] (https://github.com/Siminov/android-hybrid/wiki/Group-Concat)

#### 5.5 Database Transaction API's
- [Begin Transaction] (https://github.com/Siminov/android-hybrid/wiki/Begin-Transaction)
- [Commit Transaction] (https://github.com/Siminov/android-hybrid/wiki/Commit-Transaction)
- [End Transaction] (https://github.com/Siminov/android-hybrid/wiki/End-Transaction)

#### 5.6 Handling Database Relationship's
- [One to One] (https://github.com/Siminov/android-hybrid/wiki/One-to-One)
- [One to Many] (https://github.com/Siminov/android-hybrid/wiki/One-to-Many)
- [Many to One] (https://github.com/Siminov/android-hybrid/wiki/Many-to-One)
- [Many to Many] (https://github.com/Siminov/android-hybrid/wiki/Many-to-Many)


#### 5.7 Making Transaction Thread Safe
- [How It Works] (https://github.com/Siminov/android-hybrid/wiki/Making-Transaction-Thread-Safe)

## 6. Database Encryption

- [SQLCipher] (https://github.com/Siminov/android-hybrid/wiki/SQLCipher)

## 7. Database Layer

- [IDatabase Interface] (https://github.com/Siminov/android-hybrid/wiki/IDatabase-Interface)
- [IDataTypeHandler Interface] (https://github.com/Siminov/android-hybrid/wiki/IDataTypeHandler-Interface)
- [IQueryBuilder Interface] (https://github.com/Siminov/android-hybrid/wiki/IQueryBuilder-Interface)

## 8. Service

- [Creating a service] (https://github.com/Siminov/android-hybrid/wiki/Creating-a-service)
- [Creating a service descriptor] (https://github.com/Siminov/android-hybrid/wiki/Creating-a-service-descriptor)
- [Starting a service] (https://github.com/Siminov/android-hybrid/wiki/Starting-a-service)
- [Shutting down a service] (https://github.com/Siminov/android-hybrid/wiki/Shutting-down-a-service)
- [Types of service execution] (https://github.com/Siminov/android-hybrid/wiki/Types-of-service-execution)
- [Managing the service lifecycle] (https://github.com/Siminov/android-hybrid/wiki/Managing-the-service-lifecycle)
- [Creating a service request] (https://github.com/Siminov/android-hybrid/wiki/Creating-a-service-request)
- [Referring resources] (https://github.com/Siminov/android-hybrid/wiki/Referring-resources)

## 9. Sync

- [Creating a sync request] (https://github.com/Siminov/android-hybrid/wiki/Creating-a-sync-request)

## 10. Notification

- [Handing notification] (https://github.com/Siminov/android-hybrid/wiki/Handing-notification)

## 11. Siminov Adapter
- [Using Siminov Adapter] (https://github.com/Siminov/android-hybrid/wiki/Siminov-Adapter)


## 12. Handling Libraries

- [Setting Up A Library Project] (https://github.com/Siminov/android-hybrid/wiki/Setting-Up-A-Library-Project)
- [Referencing A Library Project] (https://github.com/Siminov/android-hybrid/wiki/Referencing-A-Library-Project)
- [Configure Application With Library] (https://github.com/Siminov/android-hybrid/wiki/Configure-Application-With-Library)

## 13. Exceptions
- [Siminov Exception] (https://github.com/Siminov/android-hybrid/wiki/Siminov-Exception)
- [Deployment Exception] (https://github.com/Siminov/android-hybrid/wiki/Deployment-Exception)
- [Database Exception] (https://github.com/Siminov/android-hybrid/wiki/Database-Exception)
- [Service Exception] (https://github.com/Siminov/android-hybrid/wiki/Service-Exception)
- [Sync Exception] (https://github.com/Siminov/android-hybrid/wiki/Sync-Exception)
- [Connection Exception] (https://github.com/Siminov/android-hybrid/wiki/Connection-Exception)
- [Notification Exception] (https://github.com/Siminov/android-hybrid/wiki/Notification-Exception)



[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/e33c820e69c79ca01d7a6187045be8d6 "githalytics.com")](http://githalytics.com/Siminov/android-hybrid)
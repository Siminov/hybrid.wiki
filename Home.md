# Siminov Hybrid - Wiki 

> A hybrid application, by definition is derived from a combination of technologies, approaches or elements of different kinds. With respect to mobile applications, a hybrid application leverages best of both native and mobile hybrid technologies or other technologies.

> In hybrid environment, it is very difficult to handle database and hybrid service calls. Siminov makes application developer life easy by mapping JavaScript/Native model objects (Android - Java | iOS - Objective C | Windows - C#) to relational database and handling all hybrid service calls using the native container capability.

> Siminov can be used with PhoneGap, React, Sencha, Xamarin. It enables application developers to build applications for mobile devices using JavaScript, HTML5 and CSS3, instead of device-specific languages.

> Siminov not only takes care of the mapping from JavaScript/Native model classes to database tables (and from JavaScript/Native model data types to SQL data types), but also provides data query and retrieval facilities. It can significantly reduce development time otherwise spent with manual data handling in SQLite. Siminov design goal is to relieve the developer from 99% of common data persistence-related programming tasks by eliminating the need for manual, hand-crafted data processing using SQLite. However, unlike many other persistence solutions, Siminov does not hide the power of SQLite from you and guarantees that your investment in relational technology and knowledge is as valid as always.

> - [Preface] (https://github.com/Siminov/android-hybrid/wiki/Preface)
> - [About] (https://github.com/Siminov/android-hybrid/wiki/About)
> - [Obtaining] (https://github.com/Siminov/android-core/wiki/Release-Bundle-Downloads)

## 1. Project Setup

* [Core] (https://github.com/Siminov/android-core/wiki/Using-Core-Build)
* [Connect] (https://github.com/Siminov/android-connect/wiki/Using-Connect-Build)
* [Cordova Integration] (https://github.com/Siminov/android-hybrid/wiki/Using-Cordova-Build)
* [React Native] (https://github.com/Siminov/android-hybrid/wiki/Using-React-Native-Build)

## 2. Configuring Application

- [Siminov Descriptors] (https://github.com/Siminov/android-hybrid/wiki/Siminov-Descriptors)
- [Configuring Application Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Application-Descriptor)
- [Configuring DatabaseDescriptor] (https://github.com/Siminov/android-core/wiki/Configuring-Database-Descriptor)
- [Configuring Entity Descriptor] (https://github.com/Siminov/android-core/wiki/Configuring-Entity-Descriptor)
- [Configuring Library Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Library-Descriptor)
- [Configuring Service Descriptor] (https://github.com/Siminov/android-connect/wiki/Configuring-Service-Descriptor)
- [Configuring Sync Descriptor] (https://github.com/Siminov/android-connect/wiki/Configuring-Sync-Descriptor)
- [Configuring Adapter Descriptor] (https://github.com/Siminov/android-hybrid/wiki/Configuring-Adapter-Descriptor)



## 3. Start With Hybrid

- [Initializing Core] (https://github.com/Siminov/android-core/wiki/Initializing-Core)
- [Initializing Connect] (https://github.com/Siminov/android-connect/wiki/Initializing-Connect)
- [Initializing Hybrid] (https://github.com/Siminov/android-hybrid/wiki/Initializing-Hybrid)
- [Handling Multiple Schema] (https://github.com/Siminov/android-core/wiki/Handling-Multiple-Schema)


## 4. Event Notifiers

- [Siminov Events] (https://github.com/Siminov/android-core/wiki/Siminov-Event)
- [Database Events] (https://github.com/Siminov/android-core/wiki/Database-Event)
- [Sync Events] (https://github.com/Siminov/android-connect/wiki/Sync-Event)
- [Notification Events] (https://github.com/Siminov/android-connect/wiki/Notification-Event)


## 5. Database API's

#### 5.1 Data Types
- [Model - SQLite] (https://github.com/Siminov/android-core/wiki/Model-to-SQLite-Data-Types)

#### 5.2 Basic Database APS's
- [Create Database] (https://github.com/Siminov/android-core/wiki/Create-Database)
- [Drop Database] (https://github.com/Siminov/android-core/wiki/Drop-Database)
- [Create Table] (https://github.com/Siminov/android-core/wiki/Create-Table)
- [Drop Table] (https://github.com/Siminov/android-core/wiki/Drop-Table)
- [Create Index] (https://github.com/Siminov/android-core/wiki/Create-Index)
- [Drop Index] (https://github.com/Siminov/android-core/wiki/Drop-Index)
- [Select] (https://github.com/Siminov/android-core/wiki/Select)
- [Save] (https://github.com/Siminov/android-core/wiki/Save)
- [Update] (https://github.com/Siminov/android-core/wiki/Update)
- [Save Or Update] (https://github.com/Siminov/android-core/wiki/Save-Or-Update)
- [Delete] (https://github.com/Siminov/android-core/wiki/Delete)

#### 5.3 Database Utils API's
- [Get Database Descriptor] (https://github.com/Siminov/android-core/wiki/Get-Database-Descriptor)
- [Get Entity Descriptor] (https://github.com/Siminov/android-core/wiki/Get-Entity-Descriptor)
- [Get Table Name] (https://github.com/Siminov/android-core/wiki/Get-Table-Name)
- [Get Column Names] (https://github.com/Siminov/android-core/wiki/Get-Column-Names)
- [Get Column Values] (https://github.com/Siminov/android-core/wiki/Get-Column-Values)
- [Get Column Types] (https://github.com/Siminov/android-core/wiki/Get-Column-Types)
- [Get Primary Keys] (https://github.com/Siminov/android-core/wiki/Get-Primary-Keys)
- [Get Mandatory Fields] (https://github.com/Siminov/android-core/wiki/Get-Mandatory-Fields)
- [Get Unique Fields] (https://github.com/Siminov/android-core/wiki/Get-Unique-Fields)
- [Get Foreign Keys] (https://github.com/Siminov/android-core/wiki/Get-Foreign-Keys)

#### 5.4 Database Aggregation API's
- [Count] (https://github.com/Siminov/android-core/wiki/Count)
- [Average] (https://github.com/Siminov/android-core/wiki/Average)
- [Sum] (https://github.com/Siminov/android-core/wiki/Sum)
- [Total] (https://github.com/Siminov/android-core/wiki/Total)
- [Minimum] (https://github.com/Siminov/android-core/wiki/Minimum)
- [Maximum] (https://github.com/Siminov/android-core/wiki/Maximum)
- [Group Concat] (https://github.com/Siminov/android-core/wiki/Group-Concat)

#### 5.5 Database Transaction API's
- [Begin Transaction] (https://github.com/Siminov/android-core/wiki/Begin-Transaction)
- [Commit Transaction] (https://github.com/Siminov/android-core/wiki/Commit-Transaction)
- [End Transaction] (https://github.com/Siminov/android-core/wiki/End-Transaction)

#### 5.6 Handling Database Relationship's
- [One to One] (https://github.com/Siminov/android-core/wiki/One-to-One)
- [One to Many] (https://github.com/Siminov/android-core/wiki/One-to-Many)
- [Many to One] (https://github.com/Siminov/android-core/wiki/Many-to-One)
- [Many to Many] (https://github.com/Siminov/android-core/wiki/Many-to-Many)


#### 5.7 Making Transaction Thread Safe
- [How It Works] (https://github.com/Siminov/android-core/wiki/Making-Transaction-Thread-Safe)

## 6. Database Upgrade
- [Database Version Handling] (https://github.com/Siminov/android-core/wiki/Database-Upgrade)

## 7. Database Encryption

- [SQLCipher] (https://github.com/Siminov/android-core/wiki/SQLCipher)

## 8. Database Layer

- [Database Interface] (https://github.com/Siminov/android-core/wiki/Database-Interface)
- [Data Type Handler Interface] (https://github.com/Siminov/android-core/wiki/Data-Type-Handler-Interface)
- [Query Builder Interface] (https://github.com/Siminov/android-core/wiki/Query-Builder-Interface)

## 9. Service

- [Creating a service] (https://github.com/Siminov/android-connect/wiki/Creating-a-service)
- [Creating a service descriptor] (https://github.com/Siminov/android-connect/wiki/Creating-a-service-descriptor)
- [Starting a service] (https://github.com/Siminov/android-connect/wiki/Starting-a-service)
- [Shutting down a service] (https://github.com/Siminov/android-connect/wiki/Shutting-down-a-service)
- [Types of service execution] (https://github.com/Siminov/android-connect/wiki/Types-of-service-execution)
- [Managing the service lifecycle] (https://github.com/Siminov/android-connect/wiki/Managing-the-service-lifecycle)
- [Creating a service request] (https://github.com/Siminov/android-connect/wiki/Creating-a-service-request)
- [Referring resources] (https://github.com/Siminov/android-connect/wiki/Referring-resources)

## 10. Sync

- [Creating a sync request] (https://github.com/Siminov/android-connect/wiki/Creating-a-sync-request)

## 11. Notification

- [Handing notification] (https://github.com/Siminov/android-connect/wiki/Handing-notification)

## 12. Siminov Adapter
- [Using Adapter] (https://github.com/Siminov/android-hybrid/wiki/Using-Adapter)


## 13. Handling Libraries

- [Setting Up A Library Project] (https://github.com/Siminov/android-core/wiki/Setting-Up-A-Library-Project)
- [Referencing A Library Project] (https://github.com/Siminov/android-core/wiki/Referencing-A-Library-Project)
- [Configure Application With Library] (https://github.com/Siminov/android-core/wiki/Configure-Application-With-Library)

## 14. Exceptions
- [Siminov Exception] (https://github.com/Siminov/android-core/wiki/Siminov-Exception)
- [Deployment Exception] (https://github.com/Siminov/android-core/wiki/Deployment-Exception)
- [Database Exception] (https://github.com/Siminov/android-core/wiki/Database-Exception)
- [Service Exception] (https://github.com/Siminov/android-connect/wiki/Service-Exception)
- [Sync Exception] (https://github.com/Siminov/android-connect/wiki/Sync-Exception)
- [Connection Exception] (https://github.com/Siminov/android-connect/wiki/Connection-Exception)
- [Notification Exception] (https://github.com/Siminov/android-connect/wiki/Notification-Exception)
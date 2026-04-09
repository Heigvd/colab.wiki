## model

The data as defined in  the [[Data]] page.


## persistence

### JPA

We use [JPA](https://en.wikipedia.org/wiki/Jakarta_Persistence) with [EclipseLink](https://eclipse.dev/eclipselink/) implementation to persist data in a PostgreSQL relational database.

Each JPA entity has a [DAO](https://en.wikipedia.org/wiki/Data_access_object) a with [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations.

An `EntityListener` is defined in `orm.xml`. It checks the permissions before doing any operation on the database. It registers changes so that we can broadcast them. It set tracking data so that we know who and when data is created, updated, erased.

`persistence.xml` configures the persistence behaviour.

### JCR

Downloaded file persistence is managed with [JackRabbit Oak](https://jackrabbit.apache.org/oak) in a [Mongo database](https://www.mongodb.com/).

### YJS
Collaborative multi-user writing tool, see [YJS](https://yjs.dev).

## controller

Controller called by REST API, such as data management and fine-tuned operations.


## rest api


## exceptions

see [Exceptions.drawio](https://drive.google.com/file/d/1pJdQsTSp9ZaGIlS-QBexVH-HKvG6B5gH/view?usp=drive_link).


## security

Permission conditions are defined to check each access and change, see [Permission conditions.drawio](https://drive.google.com/file/d/12X2A_9-uIZ6giSu30CI3TnyrnwYZIEYU/view?usp=drive_link) and [Permission conditions of each ColabEntity](https://docs.google.com/spreadsheets/d/1215_jFcKW3-1lahP8DJ6cmzRbVYbhPBA7tBDZEB_ZVE/edit?usp=drive_link).

The authentication has a limit of failed attempts.

## broadcast

The `EntityListener` registers changes to be broadcasted.

Clients subscribe to channels to be aware of changes.


## setup
The following settings can be set
* per file maximum size
* per project file storage quota
* whether the "create an account" button should be displayed
* the number of days an entity can stay in the bin before it is set as destroyed
* the number of days an entity set as destroyed is kept before real deletion
* the timestamp of the last terms of use


## presence
Designed to see who is online, working on the same project. It was hidden once. To debug and restore.


## microchanges

Obsolete attempt to write a collaborative multi-user writing tool.


## logging

We use [SLF4J](https://www.slf4j.org/) with [logback](https://logback.qos.ch/) implementation.

`logback.xml` configures the logs.

The logger levels can be changed via the logger admin page in the GUI.


## Liquibase

We use Liquibase to upgrade the PostgreSQL database structure, see the [[Liquibase]] page.

`db.changelog.xml` configures liquibase.
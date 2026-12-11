## Overview

Room is Google's persistence library designed to make it easier to build offline apps.  It tries to expose APIs that can leverage the full power of SQL while still providing an abstraction layer for managing the data as Java objects.  It also works well seamlessly with Google's [Architecture Components library](https://developer.android.com/topic/libraries/architecture/) for building robust high-quality production apps and can also be used along with the [[Paging Library|Paging Library Guide]] for handling large data sets.

> **Note on Room versions and languages.** This guide covers **Room 2.x** with Java entities and the `annotationProcessor` Gradle pipeline. The latest Room 2.x stable is **`2.8.5`** ([released 2026-09-09](https://developer.android.com/jetpack/androidx/releases/room)) and the 2.x line is now in maintenance mode (bug-fix patches only). A separate **Room 3.0** major version [shipped its first alpha on 2026-03-11](https://android-developers.googleblog.com/2026/03/room-30-modernizing-room.html) and [reached stable 3.0.0 on 2026-07-01](https://developer.android.com/jetpack/androidx/releases/room3) under new coordinates `androidx.room3:room3-runtime`; Room 3.0 generates **Kotlin only**, requires **[KSP](https://developer.android.com/jetpack/androidx/releases/room3)** (no KAPT or Java annotation processing), is coroutines-first, and adds Kotlin Multiplatform support including iOS, JVM desktop, JavaScript, and WebAssembly. For brand-new Kotlin/KMP projects, follow the [Room 3.0 release notes](https://developer.android.com/jetpack/androidx/releases/room3) rather than this page. If you stay on Room 2.x with Kotlin sources, swap `annotationProcessor` for `ksp` (see the Gradle section below).

## Setup

The section below describes how to setup using Room.

### Gradle configuration

First, make sure you have the Google Maven repository added:

```gradle
allprojects {
    repositories {
        google()
        mavenCentral()
    }
}
```

Next, within your `app/build.gradle`, add Room to your dependency list.  We create a separate variable to store the version number to make it easier to change later:

```gradle
ext {
   roomVersion = "2.8.5"
}

dependencies {
  // Room for simple persistence with an ORM
  implementation "androidx.room:room-runtime:$roomVersion"
  annotationProcessor "androidx.room:room-compiler:$roomVersion"  
}
```

If any of the entities or DAOs are written in Kotlin, use [KSP](https://developer.android.com/jetpack/androidx/releases/room) instead of `annotationProcessor` — KSP runs Room's processor directly on the Kotlin compiler frontend rather than going through KAPT, and the Room release notes flag it as the recommended path for Kotlin sources. See the [[Kotlin section below|Room-Guide#using-room-from-kotlin-ksp-coroutines-and-flow]] for the full KSP setup plus coroutine-based (`suspend`/`Flow`) DAO examples.

### Define schema locations

When compiling the code, the schemas for the table will be stored in a `schemas/` directory assuming this statement has been included in your `app/build.gradle` file.  These schemas should be checked into your code base.


```gradle
android {
    defaultConfig {

        javaCompileOptions {
            annotationProcessorOptions {
                arguments = ["room.schemaLocation": "$projectDir/schemas".toString()]
            }
        }
    }

}
```

The `annotationProcessorOptions` form above works for Java/`annotationProcessor` projects. For Kotlin/KSP projects (or any new project on Room 2.7+), the [Room Gradle plugin](https://developer.android.com/jetpack/androidx/releases/room) replaces it with a dedicated DSL block — it makes schemas a reproducible, cacheable Gradle input/output:

```gradle
plugins {
    id "androidx.room" version "$roomVersion"
}

room {
    schemaDirectory "$projectDir/schemas"
}
```

### Defining your Tables


Annotate your models with `@Entity`:

```java
import androidx.room.Entity;

@Entity
public class Organization {
   // ... field definitions that map to columns go here ...
}
```

Next, we need to add annotations for each of the fields within our model class that will map to columns in the database table:

```java
import androidx.room.ColumnInfo;
import androidx.room.Entity;
import androidx.room.PrimaryKey;

@Entity
public class Organization {

  @ColumnInfo
  @PrimaryKey(autoGenerate=true)
  Long id;

  @ColumnInfo
  String name;
}
```

**NOTE**: You must define at least one column to be the primary key.   You can also define composite primary keys by reviewing [this section](https://developer.android.com/training/data-storage/room/defining-data#primary-key).  Use the `autoGenerate=true` annotation to make the column auto-increment.  (Note that if you add this later, you need to update the schema of the database.)

### Defining Foreign Keys

Room allows foreign keys to be defined between objects, but explicitly disallows traversing these relations automatically.  For instance, trying to lookup an `Organization` object in `User` object in memory cannot be done.  Defining the constraints between these two tables however can still be done:


```java
@Entity(foreignKeys = @ForeignKey(entity=Organization.class, parentColumns="id", childColumns="organization_id"))
public class User  {
    @ColumnInfo
    @PrimaryKey(autoGenerate=true)
    Long id;

    @ColumnInfo
    String name;

    @ColumnInfo
    Long organization_id;
}
```

### Defining your data access Objects

We can declare the types of SQL queries we want to perform in our data access object (DAO) layer.  The following annotations can be used to get, insert, and delete a User object:

```java
@Dao
public interface UserDao {
  @Query("SELECT * FROM User WHERE id = :id")
  public User getById(Long id);

  @Insert(onConflict = OnConflictStrategy.REPLACE)
  public Long insertUser(User user);

  @Insert(onConflict = OnConflictStrategy.REPLACE)
  public Long insertOrganization(Organization organization);

  @Delete
  public void deleteUser(User user);
}
```

### Creating the database

Create a `MyDatabase.java` file and annotate your class with the `@Database` decorator to declare your database.  It should contain both the name to be used for creating the table, as well as the version number. 

```java
// bump version number if your schema changes
@Database(entities={User.class, Organization.class}, version=1)
public abstract class MyDatabase extends RoomDatabase {
  // Declare your data access objects as abstract
  public abstract UserDao userDao();

  // Database name to be used
  public static final String NAME = "MyDataBase";
}
```

**Note**: if you decide to change the schema for any tables you create later, you will need to bump the version number.  The version number should always be incremented (and never downgraded) to avoid conflicts with older database versions.  Making schema changes will update the definitions in the `app/schemas` directory as setup in the [[previous step| Room-Guide#define-schema-locations]].  You will find the actual SQL definitions to create these tables there. 

### Instantiating Room

Next, we need to instantiate `Room` in a [[custom application class|Understanding-the-Android-Application-Class]].  If you do not have an `Application` object, create one in `MyDatabaseApplication.java` as shown below:

```java
public class MyDatabaseApplication extends Application {
    
    MyDatabase myDatabase;

    @Override
    public void onCreate() {
        super.onCreate();
      
        // when upgrading versions, kill the original tables by using fallbackToDestructiveMigration(true)
        // (the no-argument overload is deprecated since Room 2.7.0; true also drops tables Room doesn't manage)
        myDatabase = Room.databaseBuilder(this, MyDatabase.class, MyDatabase.NAME).fallbackToDestructiveMigration(true).build();
    }

    public MyDatabase getMyDatabase() {
        return myDatabase;
    }
    
}
```

Modify your `AndroidManifest.xml` file to reference this Application object for the `android:name` property:

```xml
<application
        android:name=".MyDatabaseApplication"
        ...>
  <!-- ... -->
</application>
```

## Basic CRUD operations

There are a few key aspects of Room to note that differ slightly from traditional object relational mapping (ORM) frameworks:

* Usually, ORM frameworks expose a limited subset of queries.  Tables are declared as Java objects, and the relations between these tables dictate the types of queries that can be performed.  In Room, SQL inserts, updates, deletes, and complex joins are declared as **Data Access Objects (DAO)**.  The data returned from these queries simply are mapped to a Java object that will hold this information in memory.  In this way, no assumptions are made about how the data can be accessed.  The table definitions are separate from the actual queries performed.

* ORMs typically handle one-to-one and one-to-many relationships by determining the relationship between tables and expose an interface or a set of APIs that perform the SQL queries behind the scenes.  Because of the [performance implications](https://youtu.be/MfHsPGQ6bgE?t=27m37s), Room requires handling these relationships explicitly.   The query needs to be defined as DAO objects, and the data returned will need to be mapped to Java objects.

* One additional change is that Room doesn't require defining your SQL tables as a single Java object.  It allows you to maintain encapsulation between objects by allowing other Java objects to be included as part of a single table.  
Basic creation, read, update, and delete (CRUD) statements need to be defined in your data access object (DAO).  One major difference is that queries cannot be done on the main thread — all Room operations must be dispatched to a background thread. In modern Kotlin code use coroutines (`viewModelScope.launch(Dispatchers.IO) { ... }`); in Java use an `Executor`. The example below uses `runInTransaction()` to group inserts atomically (note: `runInTransaction()` runs on the caller thread, so it must itself be called from a background thread):

```java
final Organization organization = new Organization();
organization.name = "CodePath";

final User user = new User();
user.name = "John Doe";

// Get the DAO
final UserDao userDao = ((MyDatabaseApplication) getApplicationContext()).getMyDatabase().userDao();

// Define the task
((MyDatabaseApplication) getApplicationContext()).getMyDatabase().runInTransaction(new Runnable() {
  @Override
  public void run() {
    userDao.insertOrganization(organization);
    userDao.insertUser(user);
  }
});
```
### Querying Rows

All queries must be defined in the Data Access Object (DAO):

If we want to perform a User query that also retrieves the organization info into memory, we can do the following:
```java
// declare inner join here
  @Query("SELECT User.*, Organization.name AS organization_name FROM User INNER JOIN Organization " +
        "ON User.organization_id = Organization.id WHERE User.id = :id")
  public UserWithOrganization getWithOrgById(int id);
```

Notice how the organization name has been renamed using the SQL `AS` query.  This helps to sidestep naming conflicts since both the `User` and `Organization` both share the same field name.  We then need to declare a regular Java object that includes both a `User` and the organization name:

```java
class UserWithOrganization {
   // @Embedded notation flattens the properties of the User object into the object, preserving encapsulation.
   @Embedded User user;

   // organization_name renamed during SELECT query w/ Organization.name AS organization_name
   @ColumnInfo(name = "organization_name")
   String organizationName;

}
```

You can then access the properties of User within this object as we would as a normal Java object:

```java
UserWithOrganization userWithOrg = new UserWithOrganization();
User user = userWithOrg.user;
```

Suppose you wanted to query all the columns in the Organization table and have this information stored in this object.  The problem of course is that the `User` and `Organization` both have an `id` column and conflict.  To get around this issue, the `prefix` parameter can be used with the `@Embedded` notation:

```java
class UserWithOrganization {
   // @Embedded notation flattens the properties of the User object into the object, preserving encapsulation.
   @Embedded User user;

   // All fields returned from the Organization table must be prefixed with org_ (i.e. org_id, org_name, etc.)
   @Embedded(prefix="org_") Organization organization;

}
```

Our data access object would then be the following:

```java
// declare inner join here
  @Query("SELECT User.*, Organization.name AS org_name, Organization.id as org_id FROM User INNER JOIN Organization " +
        "ON User.organization_id = Organization.id WHERE User.id = :id")
  public UserWithOrganization getWithOrgById(int id);
```

We can then perform this query on a background thread. Note: `AsyncTask` is deprecated since API 30 — in new code use an `Executor` (Java) or `viewModelScope.launch(Dispatchers.IO) { ... }` (Kotlin).

```java
final UserDao userDao = ((MyDatabaseApplication) getApplicationContext()).getMyDatabase().userDao();

Executors.newSingleThreadExecutor().execute(new Runnable() {
   @Override
   public void run() {
     UserWithOrganization userWithOrganization = userDao.getWithOrgById(1);
   }
});
```

### Updating Rows

Room provides an [`@Update`](https://developer.android.com/reference/androidx/room/Update) annotation that updates rows matching the primary keys of its parameters and leaves the database unchanged if no row matches.  It can optionally return an `int` with the number of rows updated:

```java
@Dao
public interface UserDao {
  @Update
  public int updateUser(User user);
```

Alternatively, an `@Insert` method with `OnConflictStrategy.REPLACE` (as used throughout this guide) replaces an existing row that has the same primary key, or inserts a new one.  The row ID will be returned if the return type is declared as a `Long` type:

```java
@Dao
public interface UserDao {
  @Insert(onConflict = OnConflictStrategy.REPLACE)
  // return the new rowId as Long
  public Long insertUser(User user);
```

Multiple row IDs can also be returned if the parameter is an array or collection:

```java
@Dao
public interface UserDao {
  @Insert(onConflict = OnConflictStrategy.REPLACE)
  public Long[] insertUsers(User... users);
```

Remember again that you need to dispatch the task in a separate thread. Note: `AsyncTask` is deprecated since API 30 — in new code use an `Executor` (Java) or `viewModelScope.launch(Dispatchers.IO) { ... }` (Kotlin).

```java
final UserDao userDao = ((MyDatabaseApplication) getApplicationContext()).getMyDatabase().userDao();

Executors.newSingleThreadExecutor().execute(new Runnable() {
  @Override
  public void run() {
      userDao.insertUsers(users);
  }
});
```

### Deleting Rows

Deleting requires either a class annotated as an Entity or a collection:

```java
@Delete
public void deleteUser(User user);

@Delete
public void deleteAll(User user1, User user2);
```

## Database Transactions

You can leverage the `runInTransaction()` method that comes with Room:

```java
((MyDatabaseApplication) getApplicationContext()).getMyDatabase().runInTransaction(new Runnable() {
  @Override
  public void run() {
    UserDao userDao = ((MyDatabaseApplication) getApplicationContext()).getMyDatabase().userDao();
    userDao.insertOrganization(organization);
    userDao.insertUser(user);
  }
});
```

## Using Room from Kotlin (KSP, coroutines, and Flow)

Everything above works from Kotlin too, but Kotlin projects should swap the annotation-processing toolchain for KSP and let coroutines replace the explicit `Executor` dispatch shown in the Java sections. This section mirrors the page's structure — Gradle setup, entities, DAO, then usage — in Kotlin.

### Gradle configuration with KSP

Apply the [KSP plugin](https://developer.android.com/build/migrate-to-ksp) in your **root** `build.gradle`, then in `app/build.gradle`, and swap `annotationProcessor` for `ksp`:

```gradle
// root build.gradle — version 2.3.11 is current as of 2026-08;
// see https://github.com/google/ksp/releases for the latest release
plugins {
    id 'com.google.devtools.ksp' version '2.3.11' apply false
}
```

```gradle
// app/build.gradle
plugins {
    id 'com.google.devtools.ksp'
}

dependencies {
  implementation "androidx.room:room-runtime:$roomVersion"
  ksp "androidx.room:room-compiler:$roomVersion"

  // optional — Kotlin extensions and coroutines support (withTransaction, etc.)
  implementation "androidx.room:room-ktx:$roomVersion"
}
```

Per the [Room release notes](https://developer.android.com/jetpack/androidx/releases/room), `room-ktx` is still a separate optional artifact on Room 2.x; it provides the coroutine extensions used in the transaction example below. For schema exports, use the [[Room Gradle plugin|Room-Guide#define-schema-locations]] shown earlier — the `annotationProcessorOptions` block does not apply to KSP.

### Entities as data classes

```kotlin
import androidx.room.ColumnInfo
import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity
data class Organization(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo val name: String
)

@Entity
data class User(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo val name: String,
    @ColumnInfo val organization_id: Long? = null
)
```

### DAOs with suspend functions and Flow

Room has first-class coroutine support in the DAO layer, per the [asynchronous queries guide](https://developer.android.com/training/data-storage/room/async-queries):

* **One-shot** reads and writes are marked `suspend` — Room runs them off the main thread for you, so no `Executor` or `runOnUiThread()` plumbing is needed.
* **Observable** queries return a [`Flow`](https://developer.android.com/training/data-storage/room/async-queries#observable) and are *not* `suspend` — the returned `Flow` re-emits the query result whenever the referenced table changes.

```kotlin
import androidx.room.Dao
import androidx.room.Delete
import androidx.room.Insert
import androidx.room.OnConflictStrategy
import androidx.room.Query
import kotlinx.coroutines.flow.Flow

@Dao
interface UserDao {
  // One-shot queries: suspend functions
  @Query("SELECT * FROM User WHERE id = :id")
  suspend fun getById(id: Long): User?

  @Insert(onConflict = OnConflictStrategy.REPLACE)
  suspend fun insertUser(user: User): Long

  @Insert(onConflict = OnConflictStrategy.REPLACE)
  suspend fun insertOrganization(organization: Organization): Long

  @Delete
  suspend fun deleteUser(user: User)

  // Observable query: returns Flow and is NOT suspend —
  // it re-emits the full result whenever the User table changes
  @Query("SELECT * FROM User")
  fun getAll(): Flow<List<User>>
}
```

### Calling the DAO from a ViewModel

With coroutines there is no `Executors.newSingleThreadExecutor()` boilerplate — launch the suspend call in a coroutine scope such as `viewModelScope`, and expose the `Flow` directly:

```kotlin
class UsersViewModel(private val db: MyDatabase) : ViewModel() {

    private val userDao = db.userDao()

    // Re-emits whenever the User table changes; collect it from the UI layer
    val users: Flow<List<User>> = userDao.getAll()

    fun addUser(user: User) {
        viewModelScope.launch {
            userDao.insertUser(user) // suspend call — Room dispatches it off the main thread
        }
    }
}
```

### Transactions with coroutines

`room-ktx` provides a [`withTransaction`](https://developer.android.com/reference/kotlin/androidx/room/package-summary) suspend extension that plays the role of `runInTransaction()` inside a coroutine. Inside the same ViewModel as above:

```kotlin
fun addUserWithOrganization(organization: Organization, user: User) {
    viewModelScope.launch {
        db.withTransaction {
            userDao.insertOrganization(organization)
            userDao.insertUser(user)
        }
    }
}
```

## Common Questions

> Question: How do I inspect the SQLite data stored on the device?

In order to inspect the persisted data, we need to [[use adb to query or download the data|Local-Databases-with-SQLiteOpenHelper#sqlite-database-debugging]].  You can also take a look at using the [[Stetho|Troubleshooting-Common-Issues#database-inspection]] library, which provides a way to use Chrome to inspect the local data.

> Question: How does Room handle duplicate IDs?  For example, I want to make sure no duplicate twitter IDs are inserted.  Is there a way to specify a column is the primary key in the model?

Simply annotate the post ID column as the `@PrimaryKey` annotation:

```java
@Entity
public class SampleModel {

    @PrimaryKey
    @ColumnInfo
    int remoteId;

    // ... set the remote id based on the json response
}
```

Make sure to **uninstall the app** afterward on the emulator to ensure the schema changes take effect. Note that you may need to manually ensure that you don't attempt to re-create existing objects by verifying they are not already in the database **as shown below**.

> Question: How do you specify the data type (int, text)?  Does Room automatically know what the column type should be?

The type is inferred automatically from the type of the field.

> Question: How do I store dates into Room?

Room supports type converters:

```java
@ColumnInfo
Date timestamp;
```

Then you would define a `DateConverter` class similar to the following:


```java
public class DateConverter {
    @TypeConverter
    public static Date toDate(Long timestamp) {
        return timestamp == null ? null : new Date(timestamp);
    }

    @TypeConverter
    public static Long toTimestamp(Date date) {
        return date == null ? null : date.getTime();
    }
}
```

Finally, register the converter with the [`@TypeConverters`](https://developer.android.com/reference/androidx/room/TypeConverters) annotation.  Placed on the `@Database` class, it lets all DAOs and entities in that database use the converter:

```java
@Database(entities={User.class, Organization.class}, version=1)
@TypeConverters({DateConverter.class})
public abstract class MyDatabase extends RoomDatabase {
  // ...
}
```

> Question: Is it possible to do joins with Room?

You must define the queries directly as Data Access Objects (DAO).  The return type defined in these interfaces must match the data returned.  See the example above in the [[querying rows|Room-Guide#querying-rows]] section.  For more background on how Room differs from traditional ORM frameworks, see the [[Basic CRUD operations|Room-Guide#basic-crud-operations]] section earlier in this guide.

## References

* <https://www.youtube.com/watch?v=MfHsPGQ6bgE>

[Room Basics - DAO, Database and Entity](https://inspirecoding.app/room-basics-dao-database-and-entity/)
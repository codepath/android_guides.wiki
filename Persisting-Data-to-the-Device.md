## Overview

The Android framework offers several options and strategies for persistence:

 * **Shared Preferences** - Easily save basic data as key-value pairs in a private persisted dictionary.
 * **Local Files** - Save arbitrary files to internal or external device storage.
 * **SQLite Database** - Persist data in tables within an application specific database.
 * **ORM** - Describe and persist model objects using a higher level query/update syntax.

### Use Cases

Each storage option has typical associated use cases as follows:

 * **Shared Preferences** - Used for app preferences, keys and session information.
 * **Local Files** - Often used for blob data or data file caches (i.e disk image cache)
 * **SQLite Database** - Used for complex local data manipulation or for raw speed 
 * **ORM** - Used to store simple relational data locally to reduce SQL boilerplate

Note that a typical app **utilizes all of these storage options** in different ways.

### Shared Preferences

Settings can be persisted for your application by using [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) to persist key-value pairs.  

To retrieve an existing `username` key from your Shared Preferences, you can type the following. `PreferenceManager` here is `androidx.preference.PreferenceManager` from the `androidx.preference:preference` library; the framework `android.preference.PreferenceManager` is deprecated in favor of the [AndroidX Preference Library](https://developer.android.com/reference/androidx/preference/PreferenceManager). See [[Storing and Accessing SharedPreferences|Storing-and-Accessing-SharedPreferences]] for the dependency line.

```java
SharedPreferences pref =   
    PreferenceManager.getDefaultSharedPreferences(this);
String username = pref.getString("username", "n/a"); 
```

SharedPreferences can be edited by getting access to the Editor instance:

```java
SharedPreferences pref =   
    PreferenceManager.getDefaultSharedPreferences(this);
SharedPreferences.Editor edit = pref.edit();
edit.putString("username", "billy");
edit.putString("user_id", "65");
edit.apply();
```

### Local Files

Android can read/write files to internal as well as external storage. Applications have access to an application-specific directory where preferences and sqlite databases are also stored. Every Activity has helpers to get the writable directory. File I/O API is a subset of the normal Java File API.

Writing files is as simple as getting the stream using `openFileOutput` method and writing to it using a BufferedWriter:

```java
// Use Activity method to create a file in the writable directory.
// MODE_WORLD_WRITEABLE / MODE_WORLD_READABLE were deprecated in API level 17 —
// use MODE_PRIVATE and share files via FileProvider/ContentProvider instead.
FileOutputStream fos = openFileOutput("filename", MODE_PRIVATE);
// Create buffered writer
BufferedWriter writer = new BufferedWriter(new OutputStreamWriter(fos));
writer.write("Hi, I'm writing stuff");
writer.close();
```

Reading the file back is then just using a `BufferedReader` and then building the text into a StringBuilder:

```java
BufferedReader input = null;
input = new BufferedReader(
new InputStreamReader(openFileInput("filename")));
String line;
StringBuilder buffer = new StringBuilder();
while ((line = input.readLine()) != null) {
  buffer.append(line + "\n");
}
input.close();
String text = buffer.toString();
```

You can also inspect and transfer files to emulators or devices using the [Device Explorer](https://developer.android.com/studio/debug/device-file-explorer) (`View` -> `Tool Windows` -> `Device Explorer`), which allows you to access the file system on the device.

### SQLite

For maximum control, developers can use SQLite directly by leveraging the [SQLiteOpenHelper](https://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper) for executing SQL requests and managing a local database:

```java
public class TodoItemDatabase extends SQLiteOpenHelper { 
    public TodoItemDatabase(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }
 
    // This is where we need to write create table statements. 
    // This is called when database is created.
    @Override
    public void onCreate(SQLiteDatabase db) {
    	// SQL for creating the tables
    }
 
    // This method is called when database is upgraded like 
    // modifying the table structure, 
    // adding constraints to database, etc
    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, 
        int newVersion) {
    	// SQL for upgrading the tables
    }
}
```

Check out our [[managing databases with SQLiteOpenHelper|Local-Databases-with-SQLiteOpenHelper]] guide for a more detailed look at working with SQLite. In many cases, rather than interacting with SQL directly, Android apps can leverage one of the many available higher-level ORMs (object relational mappers) to persist Java models to a database table as shown below. If needed, we can also [[access the SQLite database for debugging|Local-Databases-with-SQLiteOpenHelper#sqlite-database-debugging]].

### Object Relational Mappers

Instead of accessing the SQLite database directly, there is no shortage of higher-level wrappers for managing SQL persistence. 

**Google's [[Room library|Room-Guide]] is the recommended way to persist structured data locally. The [official training guide](https://developer.android.com/training/data-storage/room) describes Room as providing "an abstraction layer over SQLite" — Google "highly recommends" it over using the SQLite APIs directly.**

There are many popular open-source third-party ORMs for Android, including:

 * [DBFlow](https://github.com/agrosner/DBFlow) - Newer, light syntax, fast ([[cliffnotes|DBFlow-Guide]])
 * [ActiveAndroid](https://github.com/pardom-zz/ActiveAndroid/wiki/Getting-started) ([[cliffnotes|ActiveAndroid-Guide]]) - **Unmaintained** (its [last commit](https://github.com/pardom-zz/ActiveAndroid/commit/08c6335cd7324c6e72da536b0c6fffa5a798f6a2) landed in October 2014). Use [[Room|Room-Guide]] for new projects.
 * [SugarORM](https://chennaione.github.io/sugar/index.html) - Very easy syntax, uses reflection to infer data ([[cliffnotes|Clean-Persistence-with-Sugar-ORM]])
 * [Siminov](https://github.com/Siminov/core) - Another viable alternative syntax
 * [greenDAO](https://greendao-orm.com/) - Slightly different take (DAO vs ORM)
 * [ORMLite](https://ormlite.com/sqlite_java_android_orm.shtml) - Lightweight and speed is prioritized
 * [JDXA](https://softwaretree.com/v1/products/jdxa/jdxa.html) - Simple, non-intrusive, flexible

## References

 * <https://developer.android.com/guide/topics/data/data-storage.html>
 * <https://developer.android.com/training/basics/data-storage/index.html>
 * <https://code.tutsplus.com/tutorials/data-management-options-for-android-applications--mobile-8621>
 * <https://developer.android.com/reference/android/content/SharedPreferences.html>
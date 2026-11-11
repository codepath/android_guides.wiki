## Overview

Although creating Android [Parcelables](https://developer.android.com/reference/android/os/Parcelable) is usually at least 10x faster than using Serializable, creating [[Parcelable|Using-Parcelable]] objects requires creating a lot of boilerplate code in defining exactly the stream of data that should be serialized and deserialized as documented in [[this section|Using-Parcelable#creating-a-parcelable-the-manual-way-in-java]].  

While there are IDE plugins to help facilitate the creating of these objects, another option is to leverage a third-party library called [Parceler](https://github.com/johncarl81/parceler) that will help automate this work.   Underneath the surface this library generates the necessary wrapper classes for you at compile time automatically, saving you the repetitive steps required for leveraging the performance benefits of Parcelables.

> **Note:** Parceler has not shipped a release since 1.1.13 (February 2020), and the last commit to its `master` branch landed in October 2020. For Kotlin projects, prefer the first-party [`kotlin-parcelize`](https://developer.android.com/kotlin/parcelize) Gradle plugin, which generates the `Parcelable` implementation for any class annotated with `@Parcelize` without adding a third-party dependency.

## Setup

Inside the `app/build.gradle` file add the following dependencies:

```gradle
dependencies {
    implementation 'org.parceler:parceler-api:1.1.13'
    annotationProcessor 'org.parceler:parceler:1.1.13'
}
```

Make sure to [[upgrade|Getting-Started-with-Gradle#upgrading-gradle]] to the latest Gradle version to use the `annotationProcessor` syntax. 

## Usage

### Converting a model from Serializable objects

Suppose we have an User object that implements the `Serializable` interface:

```java
public class User implements Serializable {
    private String firstName;
    private String lastName;

    public User(String firstName, String lastName) {
       this.firstName = firstName;
       this.lastName = lastName;
    }
}
```

There are several requirements to convert this object to one that can be used by this library:

1. Remove the `Serializable` interface to return the class to its original form.
2. Annotate the class with the `@Parcel` decorator.  
3. Use public or package-private fields for the data that needs to be serialized. Avoid private fields with the default field serialization strategy — Parceler can only access them through reflection, which incurs a performance penalty.
4. Create a public constructor with no arguments for the annotation library.

```java
@Parcel
public class User {
    // fields must be public or package-private
    String firstName;
    String lastName;

    // empty constructor needed by the Parceler library 
    public User() {
    }

    public User(String firstName, String lastName) {
       this.firstName = firstName;
       this.lastName = lastName;
    }
}
```

### Wrapping Up a Parcel

Next, simply wrap your objects with `Parcels.wrap()`:

```java
User user = new User("John", "Doe");
Intent intent = new Intent(this, MyActivity.class);
intent.putExtra("user", Parcels.wrap(user));
startActivity(intent);
```

### Unwrapping a Parcel

On the receiving side, we need to unwrap the object. The single-argument `Intent.getParcelableExtra(String)` overload was [deprecated in API 33](https://developer.android.com/sdk/api_diff/33/changes/android.content.Intent), so read the extra through [`IntentCompat.getParcelableExtra()`](https://developer.android.com/reference/androidx/core/content/IntentCompat#getParcelableExtra(android.content.Intent,java.lang.String,java.lang.Class%3CT%3E)) from `androidx.core` (1.10.0 or later), which takes the expected type and checks it on older API levels too:

```java
import android.os.Parcelable;
import androidx.core.content.IntentCompat;
import org.parceler.Parcels;

User user = Parcels.unwrap(
        IntentCompat.getParcelableExtra(getIntent(), "user", Parcelable.class));
```

The Parceler library works by using the `@Parcel` annotation to generate the wrapper classes for you.  It works with many of the most standard Java types, including the ones defined [here](https://github.com/johncarl81/parceler#parcel-attribute-types).

### How it works

You can also look at your `app/build/generated/source/apt` directory to see how it generates these wrapper classes.  Parceler essentially handles the steps described in [[this section|Using-Parcelable#creating-a-parcelable-the-manual-way-in-java]].

<img src="https://imgur.com/6cR07Ae.png"/> 

## Using with ORM libraries

Some ORM libraries require extending the Java object with fields that Parceler is unable to serialize or deserialize.  In these cases, you should limit what fields should be analyzed in the inheritance using the `@Parcel(analyze={})` decorator:

```java
@Parcel(analyze={User.class})   // add Parceler annotation here
public class User extends BaseModel {
}
```

In this case only parameters from User class will be serialized avoiding any fields from BaseModel.

* [[DBFlow|DBFlow-Guide#using-with-the-parceler-library]]
* [Realm.IO](https://github.com/johncarl81/parceler/issues/57)

## Troubleshooting

* Getting `java.lang.ClassCastException: SomeObject$$Parcelable cannot be cast to SomeObject` when extracting a Parcel from a `Bundle`?
  * Be sure to call `Parcels.unwrap` when extracting the parcel from the `Bundle`:

    ```java
    User user = Parcels.unwrap(
            IntentCompat.getParcelableExtra(someIntent, "user", Parcelable.class));
    ```

* Getting a null exception when accessing a member instance stored within a `Parceler` object? 
  * Be sure that **all custom java objects** stored as fields within a Parceler object are **themselves also Parcels**. 
  * Make sure that every parceled field is properly converted into a `Parceler` object.
  * Breakpoint at the point right before the object is being wrapped and verify the member field is correct.
  * Breakpoint again at the point right after the object is extracted and unwrapped and verify member field is correct.

## References

* <http://parceler.org/>
## Overview

"Magic constants" or type annotations are regular old Java constants decorated in a way that allows tools to recognize them as special values. Their syntax is not different from any other Java constant. Instead, an annotation with an easily readable name which lists all related constants has to be created. 

This annotation can then decorate a return value or a method parameter, giving hints to tools you use about the values that are accepted or can be expected. Their main purpose is to enforce type safety for method parameters and/or method return values while writing the source code.

This is typically used to **replace enums**. Earlier versions of Google's memory guidance discouraged enums ("Enums often require more than twice as much memory as static constants"), but the current [Manage your app's memory](https://developer.android.com/topic/performance/memory/manage-app-memory) guide no longer contains that advice. It now says more generally: "If your abstractions aren't significantly beneficial, avoid them." The [Android framework API guidelines](https://android.googlesource.com/platform/developers/docs/+/refs/heads/main/api-guidelines/framework.md) still state that "IntDefs must be used over enums in all platform APIs, and should be strongly considered in unbundled, library APIs", mainly because an `IntDef` lets an API add values over time. The same guidelines list the trade-off: enums are an idiomatic language feature with compile-time verification, while `IntDef` values stay plain primitives at runtime.

## IntDef

`IntDef` is a way of replacing an integer enum where there's a parameter that should only accept explicit int values. For example, suppose we want to record the type of a feed item as shown below:

```java
public class ItemTypeDescriptor {
  public static final int TYPE_MUSIC = 0;
  public static final int TYPE_PHOTO = 1;
  public static final int TYPE_TEXT = 2;

  public final int itemType;

  public ItemTypeDescriptor(int itemType) {
    this.itemType = itemType;
  }
}
```

Right now there is no validation to ensure that the type passed into the constructor is valid. We can use `IntDef` to ensure that the value is one of the expected values by adding annotations:

```java
import androidx.annotation.IntDef;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

public class ItemTypeDescriptor {
  // Describes when the annotation will be discarded
  @Retention(RetentionPolicy.SOURCE)
  // Enumerate valid values for this interface
  @IntDef({TYPE_MUSIC, TYPE_PHOTO, TYPE_TEXT})
  // Create an interface for validating int types
  public @interface ItemTypeDef {}
  // Declare the constants
  public static final int TYPE_MUSIC = 0;
  public static final int TYPE_PHOTO = 1;
  public static final int TYPE_TEXT = 2;

  public final int itemType;

  // Mark the argument as restricted to these enumerated types
  public ItemTypeDescriptor(@ItemTypeDef int itemType) {
    this.itemType = itemType;
  }
}
```

Now a call such as `new ItemTypeDescriptor(5)` is flagged by Android Studio's code inspection (and by the `lint` task) because the argument isn't one of the declared constants, while `new ItemTypeDescriptor(ItemTypeDescriptor.TYPE_PHOTO)` passes. As the [official Android annotations guide](https://developer.android.com/studio/write/annotations#typedef-annotations) notes, annotation conflicts generate warnings and don't prevent the app from compiling. Refer to that guide for more details.

In Kotlin, the same typedef is declared with an `annotation class` and `AnnotationRetention.SOURCE`, following the official guide's Kotlin sample:

```kotlin
import androidx.annotation.IntDef

// Describes when the annotation will be discarded
@Retention(AnnotationRetention.SOURCE)
// Enumerate valid values for this annotation
@IntDef(TYPE_MUSIC, TYPE_PHOTO, TYPE_TEXT)
annotation class ItemTypeDef

// Declare the constants
const val TYPE_MUSIC = 0
const val TYPE_PHOTO = 1
const val TYPE_TEXT = 2

// Mark the argument as restricted to these enumerated types
class ItemTypeDescriptor(@ItemTypeDef val itemType: Int)
```

## StringDef

`StringDef` is similarly a way of replacing a string enum where there's a parameter that should only accept explicit string values. For example, suppose we want to record the value for a setting as shown below:

```java
public class FilterColorDescriptor {
  public static final String FILTER_BLUE = "blue";
  public static final String FILTER_RED = "red";
  public static final String FILTER_GRAY = "gray";

  public final String filterColor;

  public FilterColorDescriptor(String filterColor) {
    this.filterColor = filterColor;
  }
}
```

Right now there is no validation to ensure that the type passed into the constructor is valid. We can use `StringDef` to ensure that the value is one of the expected values by adding annotations:

```java
import androidx.annotation.StringDef;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

public class FilterColorDescriptor {
  // Describes when the annotation will be discarded
  @Retention(RetentionPolicy.SOURCE)
  // Enumerate valid values for this interface
  @StringDef({FILTER_BLUE, FILTER_RED, FILTER_GRAY})
  // Create an interface for validating String types
  public @interface FilterColorDef {}
  // Declare the constants
  public static final String FILTER_BLUE = "blue";
  public static final String FILTER_RED = "red";
  public static final String FILTER_GRAY = "gray";

  public final String filterColor;

  // Mark the argument as restricted to these enumerated types
  public FilterColorDescriptor(@FilterColorDef String filterColor) {
    this.filterColor = filterColor;
  }
}
```

Now a call such as `new FilterColorDescriptor("green")` is flagged by Android Studio's code inspection because the argument isn't one of the declared constants, while `new FilterColorDescriptor(FilterColorDescriptor.FILTER_RED)` passes. Refer to the [official Android annotations guide](https://developer.android.com/studio/write/annotations#typedef-annotations) for more details.

## References

* <https://developer.android.com/studio/write/annotations#typedef-annotations>
* <https://infinum.com/blog/magic-constants-in-android-development/>
* <https://blog.shamanland.com/2016/02/int-string-enum.html>
## Overview

Defining view components within a layout is a critical part of Android development. Let's take a look at common views as well as common attributes of views.

### Common Views

The six most common views are:

 * **TextView** displays a formatted text label
 * **ImageView** displays an image resource
 * **Button** can be clicked to perform an action
 * **ImageButton** displays a clickable image
 * **EditText** is an editable text field for user input
 * **ListView** is a scrollable list of items containing other views

### View Identifiers

Any view can have an identifier attached that uniquely names that view for later access. You can assign a view an id within the XML layout:

```xml
<Button android:id="@+id/my_button" />
```

This id can then be accessed within the Java code for the corresponding activity (in `onCreate` of Activity for example):

```java
Button myButton = findViewById(R.id.my_button);
```

```kotlin
val myButton: Button = findViewById(R.id.my_button)
```

Another important note is that the id is what lets the system restore a view's state after a configuration change (i.e phone orientation switch). The default `onSaveInstanceState()` implementation of an activity saves transient view state, such as the text in an `EditText` or the scroll position of a `ListView`, and the [activity lifecycle guide](https://developer.android.com/topic/libraries/architecture/views/activity-lifecycle-views) notes: "In order for the Android system to restore the state of the views in your activity, each view must have a unique ID, supplied by the `android:id` attribute."

### View Height and Width

Every view has height and width properties controlling the size of the view. Height and width have to be defined in the XML for every view with:

```xml
<TextView
  android:layout_width="165dp" 
  android:layout_height="wrap_content" />
```

This can take the form of `wrap_content` (adjust height and width to the content size), `match_parent` (adjust height and width to the full size of the parent container), and a dimensions value such as `120dp`. This can be changed at runtime in a number of ways. Note that a view's `LayoutParams` object is typed by its **parent** layout (a child of a `LinearLayout` holds `LinearLayout.LayoutParams`, and so on), so retrieve and mutate the existing object rather than replacing it with a plain `ViewGroup.LayoutParams` — replacing it discards parent-specific values such as weights or constraints, and the parent casts the params back to its own type during measurement:

```java
// Change the width or height by mutating the view's existing layout params
int newInPixels = 50;
ViewGroup.LayoutParams params = view.getLayoutParams();
params.width = newInPixels;
params.height = newInPixels;
// setLayoutParams triggers a new layout pass to apply the change
view.setLayoutParams(params);
```

```kotlin
// Change the width or height by mutating the view's existing layout params
val newInPixels = 50
val params = view.layoutParams
params.width = newInPixels
params.height = newInPixels
// Assigning layoutParams triggers a new layout pass to apply the change
view.layoutParams = params
```

Or we can change just the width or height individually:

```java
int newDimensionInPixels = 50;
view.getLayoutParams().width = newDimensionInPixels;
view.getLayoutParams().height = newDimensionInPixels;
// Trigger invalidation of the view to force adjustment
view.requestLayout();
```

```kotlin
val newDimensionInPixels = 50
view.layoutParams.width = newDimensionInPixels
view.layoutParams.height = newDimensionInPixels
// Trigger invalidation of the view to force adjustment
view.requestLayout()
```

We can also set these dimensions in `dp` rather than pixels with:

```java
int newDimensionInDp = 50;
// convert 50dp to the equivalent number of pixels for this device's density
int dimensionInPixels = (int) TypedValue.applyDimension(TypedValue.COMPLEX_UNIT_DIP, newDimensionInDp,
    getResources().getDisplayMetrics());
view.getLayoutParams().width = dimensionInPixels;
view.getLayoutParams().height = dimensionInPixels;
// Trigger invalidation of the view to force adjustment
view.requestLayout();
```

```kotlin
val newDimensionInDp = 50
// convert 50dp to the equivalent number of pixels for this device's density
val dimensionInPixels = TypedValue.applyDimension(TypedValue.COMPLEX_UNIT_DIP,
	newDimensionInDp.toFloat(), resources.displayMetrics).toInt()
view.layoutParams.width = dimensionInPixels
view.layoutParams.height = dimensionInPixels
// Trigger invalidation of the view to force adjustment
view.requestLayout()
```

### Views Margin and Padding

Margins and padding values for views allows us to position and space elements in a layout.

* **Layout Margin** defines the amount of space around the outside of a view
* **Padding** defines the amount of space around the contents or children of a view.

An example of setting margins and padding:

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_margin="5dp"
        android:padding="5dp"
        android:text="Hello" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="5dp"
        android:text="Submit" />
</LinearLayout>
```

### View Gravity

Gravity can be used to define the direction of the contents of a view.

* **gravity** determines the direction that the contents of a view will align (like CSS text-align).
* **layout_gravity** determines the direction of the view within its parent (like CSS float).

An example of applying gravity:

```xml
<TextView
  android:gravity="left"
  android:layout_gravity="right"
  android:layout_width="165dp" android:layout_height="wrap_content"
  android:textSize="12sp" android:text="@string/hello_world" />
```

### View Attributes

Every view has many different attributes which can be applied to manage various properties.

* Certain properties are shared across many views such as `android:layout_width`
* Other properties are based on a view's function such as `android:textColor`

Common view attributes include:

| Attribute             | Description                     | Example Value     |
| ---------             | ------------                    | ------------      |
| `android:background`  | Background for the view         | `#ffffff`         |
| `android:onClick`     | Method to invoke when clicked   | `onButtonClicked` | 
| `android:visibility`  | Controls how view appears       | `invisible`       |
| `android:hint`        | Hint text to display when empty | `@string/hint`    |
| `android:text`        | Text to display in view         | `@string/foo`     |
| `android:textColor`   | Color of the text               | `#000000`         |
| `android:textSize`    | Size of the text                | `21sp`            |
| `android:textStyle`   | Style of the text formatting    | `bold`            |

Review the [View docs](https://developer.android.com/reference/android/view/View.html) and [TextView docs](https://developer.android.com/reference/android/widget/TextView.html) for a list of additional attributes. An example of setting view attributes:

```xml
<TextView
   android:layout_width="wrap_content"
   android:layout_height="wrap_content"
   android:text="@string/hello_world"
   android:background="#000"
   android:textColor="#fff"
   android:layout_centerHorizontal="true"
/>
```

## References

 * <https://developer.android.com/reference/android/view/View.html>
 * <https://developer.android.com/reference/android/widget/TextView.html>
 * <https://mobile.tutsplus.com/tutorials/android/android-sdk-user-interface-design/>
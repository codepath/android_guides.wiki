## Overview

[Floating action buttons](https://m3.material.io/components/floating-action-button/overview) (or **FAB**) are: “A special case of promoted actions. They are distinguished by a circled icon floating above the UI and have special motion behaviors, related to morphing, launching, and its transferring anchor point.” 

For example, if we are using an email app and we are listing the inbox folder, the promoted action might be composing a new message.

<img src="https://i.imgur.com/BE7c4xy.gif" height="350" alt="FAB1" />&nbsp;
<img src="https://i.imgur.com/qij0f3K.gif" height="350" alt="FAB2" />

The floating action button represents **the primary action** within a particular screen. More info and use cases of the FAB button from Google’s official [design specs can be found here](https://m3.material.io/components/floating-action-button/overview).

## Usage

The `FloatingActionButton` widget ships in the [Material Components library](https://github.com/material-components/material-components-android) (`com.google.android.material:material`), which Google first released as the Design Support Library at I/O 2015. Before that, third-party libraries such as [makovkastar/FloatingActionButton](https://github.com/makovkastar/FloatingActionButton) and [futuresimple/android-floating-action-button](https://github.com/futuresimple/android-floating-action-button) had to be used; both are long unmaintained and should not be used in new code.

### Floating Action Icons

The floating action button uses the **same menu icons** used for the App Bar at the top of the screen. This means the image should be single color and fit the material design guidelines. The best source for these icons is the official [Google Fonts icon library](https://fonts.google.com/icons) or the community-sourced [Material Design Icons library at Pictogrammers](https://pictogrammers.com/library/mdi/).

The easiest way to import an icon is directly within Android Studio: right click on the `res/drawable` folder and choose `New` -> `Vector Asset`, then pick the icon from the bundled material set or import a downloaded `.svg` file. This creates a [[vector drawable|Drawables#vector-drawables]] XML that scales across all densities.

### Material Components Library

Add this to your `build.gradle` file: 

```gradle
dependencies {
  implementation 'com.google.android.material:material:1.14.0'
}
```

You should now be able to add the `com.google.android.material.floatingactionbutton.FloatingActionButton` view to the layout.  The `src` attribute references the icon that should be used for the floating action.  

```xml
<com.google.android.material.floatingactionbutton.FloatingActionButton
    android:src="@drawable/ic_done"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" />
```

In addition, assuming `xmlns:app="http://schemas.android.com/apk/res-auto"` is declared as namespace the top of your layout, you can also define a custom attribute [`fabSize`](https://developer.android.com/reference/com/google/android/material/floatingactionbutton/FloatingActionButton#floatingactionbutton_fabsize) that can reference whether the button should be `normal` or `mini`. Under a Material 3 theme this discrete size mode is deprecated: the [Material Components FAB documentation](https://github.com/material-components/material-components-android/blob/master/docs/components/FloatingActionButton.md) recommends removing `app:fabSize` and using a `Widget.Material3.FloatingActionButton.*` style in place of `normal`, or a `Widget.Material3.FloatingActionButton.Small.*` style in place of `mini`. 

To place the floating action button, we will use [CoordinatorLayout](https://developer.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout.html).   A CoordinatorLayout helps facilitate interactions between views contained within it, which will be useful later to describe how to animate the button depending on scroll changes.  For now we can take advantage of a feature in CoordinatorLayout that allows us to hover one element over another.  We simply need to have the `ListView` and `FloatingActionButton` contained within the `CoordinatorLayout` and use the `layout_anchor` and `layout_anchorGravity` attributes. 

```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout
    android:id="@+id/main_content"
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

          <ListView
              android:id="@+id/lvToDoList"
              android:layout_width="match_parent"
              android:layout_height="match_parent"></ListView>

          <com.google.android.material.floatingactionbutton.FloatingActionButton
              android:layout_width="wrap_content"
              android:layout_height="wrap_content"
              android:layout_gravity="bottom|right"
              android:layout_margin="16dp"
              android:src="@drawable/ic_done"
              app:layout_anchor="@id/lvToDoList"
              app:layout_anchorGravity="bottom|right|end" />

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

The button should be placed in the bottom right corner of the screen. The recommended margin for the bottom is **16dp for phones and 24dp for tablets**. In the example above, 16dp was used.

The actual drawable size should be **24dp** according to the Google design specs.  

### Animating the Floating Action Button

When a user scrolls down a page, the floating action button should disappear. Once the page scrolls to the top, it should reappear.   

<img src="https://i.imgur.com/CEtWLA8.gif"/>

To animate this part, you will need to take advantage of [CoordinatorLayout](https://developer.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout.html), which helps choreograph animations between views defined within this layout.  

#### Converting from ListView to RecyclerView

Currently, you need to convert your ListViews to use [RecyclerView](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView). RecyclerView is the successor to ListView as described in [[this section|Using-the-RecyclerView#compared-to-listview]].  There is no support built-in for CoordinatorLayout to work with ListView. You can review 
this [[guide|Using-the-RecyclerView]] to help make the transition.

```xml
<androidx.recyclerview.widget.RecyclerView
         android:id="@+id/lvToDoList"
         android:layout_width="match_parent"
         android:layout_height="match_parent">
</androidx.recyclerview.widget.RecyclerView>
```

You must use the AndroidX version of RecyclerView. Other versions (such as Support Library) will not work with CoordinatorLayout.  Make sure to bump your `build.gradle` file:

```gradle
    implementation 'androidx.recyclerview:recyclerview:1.4.0'
```

#### Using CoordinatorLayout

Next, you must implement a [CoordinatorLayout Behavior](https://developer.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout.Behavior.html) for the Floating Action Button. This class will be used to define how the button should respond to other views contained within the same CoordinatorLayout.  

Create a class called `ScrollAwareFABBehavior` that extends from [FloatingActionButton.Behavior](https://developer.android.com/reference/com/google/android/material/floatingactionbutton/FloatingActionButton.Behavior).  Currently, the default behavior is used for the Floating Action Button to make room for the Snackbar. We want to extend this behavior to signal that we wish to handle scroll events in the vertical direction:

```java
public class ScrollAwareFABBehavior extends FloatingActionButton.Behavior {

    @Override
    public boolean onStartNestedScroll(CoordinatorLayout coordinatorLayout,
            FloatingActionButton child, View directTargetChild, View target, int nestedScrollAxes, int type) {
        return nestedScrollAxes == ViewCompat.SCROLL_AXIS_VERTICAL || 
            super.onStartNestedScroll(coordinatorLayout, child, directTargetChild, target,
            nestedScrollAxes, type);
    }

}
```
```kotlin
class ScrollAwareFABBehavior(context: Context, attrs: AttributeSet) :
    FloatingActionButton.Behavior(context, attrs) {

    override fun onStartNestedScroll(
        coordinatorLayout: CoordinatorLayout,
        child: FloatingActionButton,
        directTargetChild: View,
        target: View,
        axes: Int,
        type: Int
    ): Boolean {
        return axes == ViewCompat.SCROLL_AXIS_VERTICAL ||
            super.onStartNestedScroll(coordinatorLayout, child, directTargetChild, target, axes, type)
    }
}
```

Because scrolling will be handled by this class, a separate method [onNestedScroll()](https://developer.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout.Behavior#onNestedScroll(androidx.coordinatorlayout.widget.CoordinatorLayout,%20V,%20android.view.View,%20int,%20int,%20int,%20int,%20int,%20int%5B%5D)) will be called. We can check the Y position and determine whether to animate in or out the button. Note that the older overloads that omit the trailing `type` and `consumed` parameters are deprecated, so make sure to override the signature shown here:

```java
public class ScrollAwareFABBehavior extends FloatingActionButton.Behavior {
    // ...

    @Override
    public void onNestedScroll(CoordinatorLayout coordinatorLayout, FloatingActionButton child,
            View target, int dxConsumed, int dyConsumed, int dxUnconsumed, int dyUnconsumed,
            int type, int[] consumed) {
        super.onNestedScroll(coordinatorLayout, child, target, dxConsumed, dyConsumed, dxUnconsumed,
                dyUnconsumed, type, consumed);

        if (dyConsumed > 0 && child.getVisibility() == View.VISIBLE) {
            child.hide(new FloatingActionButton.OnVisibilityChangedListener() {
                @Override
                public void onHidden(FloatingActionButton floatingActionButton) {
                    super.onHidden(floatingActionButton);
                    floatingActionButton.setVisibility(View.INVISIBLE);
                }
            });
        } else if (dyConsumed < 0 && child.getVisibility() != View.VISIBLE) {
            child.show();
        }
    }

    // ...
}
```
```kotlin
class ScrollAwareFABBehavior(context: Context, attrs: AttributeSet) :
    FloatingActionButton.Behavior(context, attrs) {
    // ...

    override fun onNestedScroll(
        coordinatorLayout: CoordinatorLayout,
        child: FloatingActionButton,
        target: View,
        dxConsumed: Int,
        dyConsumed: Int,
        dxUnconsumed: Int,
        dyUnconsumed: Int,
        type: Int,
        consumed: IntArray
    ) {
        super.onNestedScroll(coordinatorLayout, child, target, dxConsumed, dyConsumed,
            dxUnconsumed, dyUnconsumed, type, consumed)

        if (dyConsumed > 0 && child.visibility == View.VISIBLE) {
            child.hide(object : FloatingActionButton.OnVisibilityChangedListener() {
                override fun onHidden(fab: FloatingActionButton) {
                    super.onHidden(fab)
                    fab.visibility = View.INVISIBLE
                }
            })
        } else if (dyConsumed < 0 && child.visibility != View.VISIBLE) {
            child.show()
        }
    }

    // ...
}
```

Why set the button to `View.INVISIBLE` instead of leaving it `GONE` after hiding? A view that is `GONE` no longer receives nested scroll callbacks, so the button would never reappear when scrolling back up.
   
The final step is to associate this CoordinatorLayout Behavior to the Floating Action Button.  We can define it within the XML declaration as a custom attribute `app:layout_behavior`:

```xml
<com.google.android.material.floatingactionbutton.FloatingActionButton   
    app:layout_behavior="com.codepath.floatingactionbuttontest.ScrollAwareFABBehavior" />
```

Replace the layout file's root element with a Coordinator Layout. This will ensure our ScrollAwareFABBehavior Class will call onNestedScroll().
```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >
    ... 
```

Because we are defining this behavior statically within the XML, we must also implement a `(Context, AttributeSet)` constructor to enable layout inflation to work correctly.

```java
public class ScrollAwareFABBehavior extends FloatingActionButton.Behavior {
    // ...

    public ScrollAwareFABBehavior(Context context, AttributeSet attrs) {
        super(context, attrs);
    }

   // ...
}
```

In the Kotlin version, the primary constructor declared in the class header (`class ScrollAwareFABBehavior(context: Context, attrs: AttributeSet)`) already covers this step.

If you forget to implement this last step, you will see `Could not inflate Behavior subclass` error messages. See this [example code](https://github.com/ianhanniballake/cheesesquare/blob/92bcf7c8b57459051424cd512a032c12d24a41b3/app/src/main/java/com/support/android/designlibdemo/ScrollAwareFABBehavior.java) for the full set of changes. Note that code uses the old Support Library v4.

*Note*: Normally when implementing `CoordinatorLayout` behaviors, we need to implement [layoutDependsOn()](https://developer.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout.Behavior.html#layoutDependsOn(androidx.coordinatorlayout.widget.CoordinatorLayout,%20V,%20android.view.View)) and [onDependentViewChanged()](https://developer.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout.Behavior.html#onDependentViewChanged(androidx.coordinatorlayout.widget.CoordinatorLayout,%20V,%20android.view.View)), which are used to track changes in other views contained within the CoordinatorLayout.  Since we only need to monitor scroll changes, we use the existing behavior defined for the Floating Action Button, which is currently implemented to track changes for Snackbars and AppBarLayout as discussed in this [blog post](https://android-developers.googleblog.com/2015/05/android-design-support-library.html).

### Embedding FloatingActionButton in Header

A common effect is embedding the FAB near the header.

This can be achieved by using CoordinatorLayout as the root view. We need to specify `layout_anchor` for the FAB to the top view and `layout_anchorGravity` to `bottom|right|end` like this:

```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout android:layout_width="match_parent"
              android:layout_height="match_parent"
              android:orientation="vertical">

        <LinearLayout
            android:id="@+id/viewA"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:layout_weight="0.6"
            android:background="@android:color/holo_purple"
            android:orientation="horizontal"/>

        <LinearLayout
            android:id="@+id/viewB"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:layout_weight="0.4"
            android:background="@android:color/holo_orange_light"
            android:orientation="horizontal"/>

    </LinearLayout>

    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fab"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_margin="16dp"
        android:clickable="true"
        android:src="@drawable/ic_done"
        app:layout_anchor="@id/viewA"
        app:layout_anchorGravity="bottom|right|end"/>

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

For details check out [this stackoverflow post](https://stackoverflow.com/questions/24459352/how-can-i-add-the-new-floating-action-button-between-two-widgets-layouts). See the [[CoordinatorLayout guide|Handling-Scrolls-with-CoordinatorLayout]] for more details on that layout.

## Tinting the Floating Action Button

Under a Material 3 theme, the floating action button's container color defaults to `?attr/colorPrimaryContainer`, per the [Material Components FAB documentation](https://github.com/material-components/material-components-android/blob/master/docs/components/FloatingActionButton.md).  If you wish to change it, you can use the `app:backgroundTint` attribute:

```xml
    <com.google.android.material.floatingactionbutton.FloatingActionButton

        app:backgroundTint="#ff1da1f2"/>
```

## References

* <https://m3.material.io/components/floating-action-button/overview>
* <https://github.com/material-components/material-components-android/blob/master/docs/components/FloatingActionButton.md>
* <https://developer.android.com/reference/com/google/android/material/floatingactionbutton/FloatingActionButton>

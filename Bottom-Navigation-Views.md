## Overview

[Bottom navigation bars](https://m3.material.io/components/navigation-bar/overview) provide easy navigation for switching between 3 to 5 different views. Material 3 calls this component the **navigation bar**, and it provides an alternative to [tabs](https://m3.material.io/components/tabs/overview) and [navigation drawers](https://m3.material.io/components/navigation-drawer/overview).

This guide covers both implementations:

* **Views**: the [`BottomNavigationView`](https://developer.android.com/reference/com/google/android/material/bottomnavigation/BottomNavigationView) widget from the [[Material Components library|Design-Support-Library]], covered in the next section.
* **Jetpack Compose**: the [`NavigationBar`](https://developer.android.com/develop/ui/compose/components/navigation-bar) composable, which Google recommends for new UI work — see the [[Compose section below|Bottom-Navigation-Views#jetpack-compose-navigationbar]].

<center><img src="https://imgur.com/MN4szO6.png" height="400"></center>

## Views: BottomNavigationView

Simply declare a `BottomNavigationView` instance and make sure to set `alignParentBottom=true` to ensure that the view is placed on the bottom layout:

```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/rlContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- Container for the screen content (used by the "Using with Fragments" section below) -->
    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/flContainer"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_above="@+id/bottom_navigation" />

    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/bottom_navigation"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        app:menu="@menu/menu_bottom_navigation" />
</RelativeLayout>
```

The content container uses `android:layout_above` so that its bottom edge stops at the top of the navigation bar. Without a positioning rule, a `RelativeLayout` child is [drawn at the top-left of the layout](https://developer.android.com/develop/ui/views/layout/relative) and would overlap the bar.

Next, similar to how menu items in the [[Toolbar|Using-the-App-ToolBar]], declare the tabbed items and the icons that will be displayed in a `res/menu/menu_bottom_navigation.xml` file:

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">
    <item
        android:id="@+id/action_favorites"
        android:enabled="true"
        android:icon="@drawable/ic_favorite_white_24dp"
        android:title="@string/text_favorites"
        app:showAsAction="ifRoom" />
    <item
        android:id="@+id/action_schedules"
        android:enabled="true"
        android:icon="@drawable/ic_access_time_white_24dp"
        android:title="@string/text_schedules"
        app:showAsAction="ifRoom" />
    <item
        android:id="@+id/action_music"
        android:enabled="true"
        android:icon="@drawable/ic_audiotrack_white_24dp"
        android:title="@string/text_music"
        app:showAsAction="ifRoom" />
</menu>
```
You can create the icons by choosing them from the `New` -> `Vector Asset`:

<img src="https://imgur.com/j9SkJOE.png" width="300"/>

Next, you can choose the `Action` and find the heart symbol:

<img src="https://imgur.com/K6IH2kG.png" width="300"/>

Save the file as `ic_favorite_white_24dp.xml`.  You can change the fill color after importing the vector drawable by modifying the `fillColor`:

```xml
<!-- change fill color to white -->
<path
   android:fillColor="#FFFFFFFF"
   android:pathData="M12,21.35l-1.45,-1.32C5.4,15.36 2,12.28 2,8.5 2,5.42 4.42,3 7.5,3c1.74,0 3.41,0.81 4.5,2.09C13.09,3.81 14.76,3 16.5,3 19.58,3 22,5.42 22,8.5c0,3.78 -3.4,6.86 -8.55,11.54L12,21.35z"/>
```

You can repeat this process for the other icons.  You can also download the icons directly from this [GitHub repo](https://github.com/hitherejoe/BottomNavigationViewSample/tree/master/app/src/main/res/drawable) too.

Finally, you will need to set the navigation select handler manually:

**Note:** as of `com.google.android.material:material:1.4.0`, `setOnNavigationItemSelectedListener` has been deprecated. Use `setOnItemSelectedListener` instead.

**Note:** Android Gradle Plugin 8.0 and higher [generates `R` classes with non-final fields by default](https://developer.android.com/build/releases/past-releases/agp-8-0-0-release-notes) (`android.nonFinalResIds=true`). A non-final field is not a [constant variable](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.12.4), so Java code can't use `R.id` values as `switch` case labels. Compare the item ID with `if`/`else` instead, as below. Kotlin's [`when`](https://kotlinlang.org/docs/control-flow.html) branches accept non-constant expressions, so the Kotlin version is unaffected.

```java
BottomNavigationView bottomNavigationView = findViewById(R.id.bottom_navigation);

bottomNavigationView.setOnItemSelectedListener(new NavigationBarView.OnItemSelectedListener() {
  @Override
  public boolean onNavigationItemSelected(@NonNull MenuItem item) {
    int itemId = item.getItemId();
    if (itemId == R.id.action_favorites) {
      // do something here
      return true;
    } else if (itemId == R.id.action_schedules) {
      // do something here
      return true;
    } else if (itemId == R.id.action_music) {
      // do something here
      return true;
    }
    return true;
  }
});
```
```kotlin
val bottomNavigationView: BottomNavigationView = findViewById(R.id.bottom_navigation)

bottomNavigationView.setOnItemSelectedListener { item ->
    when (item.itemId) {
        R.id.action_favorites ->
            // do something here
            true
        R.id.action_schedules ->
            // do something here
            true
        R.id.action_music ->
            // do something here
            true
        else -> true
    }
}
```

### Using with Fragments

You can use the bottom navigation view to swap Fragments. Replace the fragment inside the dedicated `FragmentContainerView` (`R.id.flContainer`) from the layout above, not the root `RelativeLayout`. Replacing into the root would add the fragment's view beside the navigation bar, where it overlaps the bar. The official [Create a fragment](https://developer.android.com/guide/fragments/create) guide strongly recommends always using a `FragmentContainerView` as the container for fragments:

```java
public class MainActivity extends AppCompatActivity {
   @Override
   protected void onCreate(Bundle savedInstanceState) {
     super.onCreate(savedInstanceState);
     setContentView(R.layout.activity_main);

     final FragmentManager fragmentManager = getSupportFragmentManager();

     // define your fragments here
     final Fragment fragment1 = new FirstFragment();
     final Fragment fragment2 = new SecondFragment();
     final Fragment fragment3 = new ThirdFragment();

     BottomNavigationView bottomNavigationView = findViewById(R.id.bottom_navigation);

     // handle navigation selection
     bottomNavigationView.setOnItemSelectedListener(
        new NavigationBarView.OnItemSelectedListener() {
          @Override
          public boolean onNavigationItemSelected(@NonNull MenuItem item) {
            Fragment fragment;
            int itemId = item.getItemId();
            if (itemId == R.id.action_favorites) {
                fragment = fragment1;
            } else if (itemId == R.id.action_schedules) {
                fragment = fragment2;
            } else {
                fragment = fragment3;
            }
            fragmentManager.beginTransaction().replace(R.id.flContainer, fragment).commit();
            return true;
         }
     });
     // Set default selection only on first launch. After a configuration change,
     // the FragmentManager restores the displayed fragment and the
     // BottomNavigationView restores its selected item.
     if (savedInstanceState == null) {
         bottomNavigationView.setSelectedItemId(R.id.action_favorites);
     }
  }
}
```
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val fragmentManager: FragmentManager = supportFragmentManager

        // define your fragments here
        val fragment1: Fragment = FirstFragment()
        val fragment2: Fragment = SecondFragment()
        val fragment3: Fragment = ThirdFragment()

        val bottomNavigationView: BottomNavigationView = findViewById(R.id.bottom_navigation)

        // handle navigation selection
        bottomNavigationView.setOnItemSelectedListener { item ->
            val fragment: Fragment = when (item.itemId) {
                R.id.action_favorites -> fragment1
                R.id.action_schedules -> fragment2
                else -> fragment3
            }
            fragmentManager.beginTransaction().replace(R.id.flContainer, fragment).commit()
            true
        }

        // Set default selection only on first launch. After a configuration change,
        // the FragmentManager restores the displayed fragment and the
        // BottomNavigationView restores its selected item.
        if (savedInstanceState == null) {
            bottomNavigationView.selectedItemId = R.id.action_favorites
        }
    }
}
```

The default selection is guarded with `savedInstanceState == null` for the same reason the [Create a fragment](https://developer.android.com/guide/fragments/create) guide guards its initial transaction. When the activity is recreated after a configuration change, the fragment in the container is restored automatically. Selecting the default item again would replace it with a fresh instance and lose its state.

### Customizing styles

The bottom navigation view also can be customized with several different options, including:
`app:itemBackground`, `app:itemIconTint`, and `app:itemTextColor`:
- `app:itemBackground` - The background for the bottom navigation's items
- `app:itemIconTint` - The tinting for the bottom navigation's items' icons
- `app:itemTextColor` - The text color for the bottom navigation's items' text

Example:
```xml
<com.google.android.material.bottomnavigation.BottomNavigationView
  app:itemBackground="@color/colorPrimary"
  app:itemIconTint="@color/white"
  app:itemTextColor="@color/white" />
```

### Customizing menu icon state

<img src="https://imgur.com/wEwveJG.png">

When a bottom navigation menu item is selected, it is in a `checked` state.  You can create a [[state list drawable|Drawables#state-list]] to render different icons depending on whether the menu item is selected:

```xml
<?xml version="1.0" encoding="utf-8"?>
<selector
    xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_checked="true" android:drawable="@drawable/instagram_home_filled_24"/>
    <item android:state_checked="false" android:drawable="@drawable/instagram_home_outline_24" />
</selector>
```
## Jetpack Compose: NavigationBar

In Jetpack Compose, the equivalent of `BottomNavigationView` is the Material 3 [`NavigationBar`](https://developer.android.com/develop/ui/compose/components/navigation-bar) composable from `androidx.compose.material3`. Instead of inflating an XML menu resource, you describe each destination as a [`NavigationBarItem`](https://developer.android.com/develop/ui/compose/components/navigation-bar) with `selected`, `onClick`, `icon`, and `label` parameters, typically inside the `bottomBar` slot of a `Scaffold`:

```kotlin
@Composable
fun MainScreen(modifier: Modifier = Modifier) {
    var selectedItem by rememberSaveable { mutableIntStateOf(0) }
    val labels = listOf("Favorites", "Schedules", "Music")
    val icons = listOf(Icons.Filled.Favorite, Icons.Filled.DateRange, Icons.Filled.PlayArrow)

    Scaffold(
        modifier = modifier,
        bottomBar = {
            NavigationBar {
                labels.forEachIndexed { index, label ->
                    NavigationBarItem(
                        selected = selectedItem == index,
                        onClick = { selectedItem = index },
                        icon = { Icon(icons[index], contentDescription = label) },
                        label = { Text(label) }
                    )
                }
            }
        }
    ) { contentPadding ->
        // Show the content for the selected destination here,
        // applying contentPadding so it isn't drawn under the bar.
    }
}
```

In a real app, each item's `onClick` usually calls `navController.navigate(...)` to swap the displayed screen — see the official [navigation bar guide](https://developer.android.com/develop/ui/compose/components/navigation-bar) for a complete example wired up to a `NavHost`, and the [Material 3 navigation bar guidelines](https://m3.material.io/components/navigation-bar/overview) for design guidance. The selection state uses `rememberSaveable` so it survives configuration changes such as rotation.

## References

* <https://m3.material.io/components/navigation-bar/overview>
* <https://developer.android.com/develop/ui/compose/components/navigation-bar>
* <https://github.com/material-components/material-components-android/blob/master/docs/components/BottomNavigation.md>
* <https://medium.com/@hitherejoe/exploring-the-android-design-support-library-bottom-navigation-drawer-548de699e8e0>

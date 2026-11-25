Google Play style swipeable tabs are built from two components: the Material Components [`TabLayout`](https://developer.android.com/reference/com/google/android/material/tabs/TabLayout), which draws the row of tabs, and the AndroidX [`ViewPager2`](https://developer.android.com/reference/kotlin/androidx/viewpager2/widget/ViewPager2), which pages between the content of each tab. A [`TabLayoutMediator`](https://developer.android.com/reference/com/google/android/material/tabs/TabLayoutMediator) keeps the two in sync. This is the approach shown in the official [swipe views with tabs guide](https://developer.android.com/guide/navigation/navigation-swipe-view-2).

> **Note:** According to the [ViewPager2 release notes](https://developer.android.com/jetpack/androidx/releases/viewpager2), the library is in maintenance mode and receives only critical fixes, and Google recommends Jetpack Compose for building new Android UIs. This guide covers the View-based approach for apps built with XML layouts and Fragments.

> **Migrating older code:** Earlier versions of this guide used `androidx.viewpager.widget.ViewPager` with a `FragmentPagerAdapter` and `tabLayout.setupWithViewPager(viewPager)`. In AndroidX Fragment, [`FragmentPagerAdapter`](https://github.com/androidx/androidx/blob/androidx-main/fragment/fragment/src/main/java/androidx/fragment/app/FragmentPagerAdapter.java) is deprecated at class level ("Switch to ViewPager2 and use FragmentStateAdapter instead"), and its single-argument `FragmentPagerAdapter(FragmentManager)` constructor is deprecated in favor of `FragmentPagerAdapter(FragmentManager, int)` with `BEHAVIOR_RESUME_ONLY_CURRENT_FRAGMENT`. If you are maintaining code built on the older `ViewPager` API, see [[ViewPager with FragmentPagerAdapter|ViewPager-with-FragmentPagerAdapter]]; new code should follow this page.

Before `TabLayout` existed, the usual way to set up tabs with Fragments was ActionBar tabs, as described in the [[ActionBar Tabs with Fragments|ActionBar-Tabs-with-Fragments]] guide. However, all methods related to navigation modes in the ActionBar class (such as `setNavigationMode()`, `addTab()`, `selectTab()`, etc.) are now deprecated.

### Setup

To implement Google Play style sliding tabs, make sure to add the [Material Components for Android library](https://github.com/material-components/material-components-android/blob/master/docs/getting-started.md) and the AndroidX `ViewPager2` library.  In your root `build.gradle`, make sure the `google()` and `mavenCentral()` entries are listed (projects created with current Android Studio versions declare these in the `dependencyResolutionManagement` block of `settings.gradle` instead — see [Manage remote repositories](https://developer.android.com/build/remote-repositories)):

```gradle
allprojects {
    repositories {
        google()
        mavenCentral()
    }
}
```

Do not add `jcenter()`: the JCenter repository [became read-only on March 31, 2021](https://developer.android.com/build/remote-repositories).

Add these dependencies to your `app/build.gradle` list (Material Components [1.14.0](https://github.com/material-components/material-components-android/releases/tag/1.14.0) and later require `minSdkVersion` 23 or higher):

```gradle
dependencies {
    implementation 'com.google.android.material:material:1.14.0'
    implementation 'androidx.viewpager2:viewpager2:1.1.0'
}
```

The Material library already depends on `viewpager2` 1.0.0; declaring `androidx.viewpager2:viewpager2` explicitly picks up the newer stable [1.1.0 release](https://developer.android.com/jetpack/androidx/releases/viewpager2) and makes the dependency visible in your own build file.

### Sliding Tabs Layout

Add a `com.google.android.material.tabs.TabLayout`, which renders the tab options, above an `androidx.viewpager2.widget.ViewPager2`, which pages between the fragments we will create:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <com.google.android.material.tabs.TabLayout
        android:id="@+id/sliding_tabs"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:tabMode="fixed" />

    <androidx.viewpager2.widget.ViewPager2
        android:id="@+id/viewpager"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />

</LinearLayout>
```

Keep the `android:id` on the `ViewPager2`: Android only saves and restores view state (such as the current page) for views that have an ID.

### Create Fragment

Now that we have the `ViewPager2` and our tabs in our layout, we should start defining the content of each of the tabs. Since each tab is just a fragment being displayed, we need to create and define the `Fragment` to be shown. You may have one or more fragments in your application depending on your requirements.

In `res/layout/fragment_page.xml` define the XML layout for the fragment which will be displayed on screen when a particular tab is selected:

```xml
<?xml version="1.0" encoding="utf-8"?>
<TextView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center" />
```

In `PageFragment.java` define the inflation logic for the fragment of tab content:

```java
// In this case, the fragment displays simple text based on the page
public class PageFragment extends Fragment {
    public static final String ARG_PAGE = "ARG_PAGE";

    private int mPage;

    public static PageFragment newInstance(int page) {
        Bundle args = new Bundle();
        args.putInt(ARG_PAGE, page);
        PageFragment fragment = new PageFragment();
        fragment.setArguments(args);
        return fragment;
    }

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        mPage = getArguments().getInt(ARG_PAGE);
    }

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        View view = inflater.inflate(R.layout.fragment_page, container, false);
        TextView textView = (TextView) view;
        textView.setText("Fragment #" + mPage);
        return view;
    }
}
```

### Implement FragmentStateAdapter

The next thing to do is to implement the adapter for your `ViewPager2`, which controls the number and order of the pages and their associated content. Extend [`FragmentStateAdapter`](https://developer.android.com/reference/kotlin/androidx/viewpager2/adapter/FragmentStateAdapter) and implement two methods: `getItemCount()`, which returns the number of pages, and `createFragment(int position)`, which returns a **new** fragment for the given position. The adapter is responsible for the fragment's lifecycle: fragments far from the visible page are destroyed with their state saved, and recreated from that state when the user swipes back. Only the current page's fragment is resumed; the other fragments it keeps are capped at `STARTED`.

```java
public class SampleFragmentStateAdapter extends FragmentStateAdapter {
    private static final int PAGE_COUNT = 3;

    public SampleFragmentStateAdapter(@NonNull FragmentActivity fragmentActivity) {
        super(fragmentActivity);
    }

    @NonNull
    @Override
    public Fragment createFragment(int position) {
        // Always return a new fragment instance here
        return PageFragment.newInstance(position + 1);
    }

    @Override
    public int getItemCount() {
        return PAGE_COUNT;
    }
}
```

`FragmentStateAdapter` has constructors that take a `FragmentActivity`, a `Fragment`, or a `FragmentManager` plus a `Lifecycle`. If your tabs live inside a fragment rather than directly in an activity, pass that fragment (`new SampleFragmentStateAdapter(this)` with a `Fragment` constructor) so the pages are managed by its child fragment manager.

Unlike the old `FragmentPagerAdapter`, this adapter has no `getPageTitle()` method; the tab titles are supplied when you connect the tabs below. The default implementation also assumes the set of pages never changes. If you add, remove, or move pages at runtime, override both `getItemId(int)` and `containsItem(long)`.

### Setup Sliding Tabs

Finally, we need to attach our `ViewPager2` to the `SampleFragmentStateAdapter` and then configure the sliding tabs with a two step process:

* In the `onCreate()` method of your activity, find the `ViewPager2` and connect the adapter.
* Create a `TabLayoutMediator` for the `TabLayout` and the `ViewPager2`, supplying a callback that configures each tab (here, by setting its title), and call `attach()` on it.

```java
public class MainActivity extends AppCompatActivity {
    private final String[] tabTitles = new String[] { "Tab1", "Tab2", "Tab3" };

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Get the ViewPager2 and set its adapter so that it can display items
        ViewPager2 viewPager = findViewById(R.id.viewpager);
        viewPager.setAdapter(new SampleFragmentStateAdapter(this));

        // Link the TabLayout and the ViewPager2; the lambda configures each tab
        TabLayout tabLayout = findViewById(R.id.sliding_tabs);
        new TabLayoutMediator(tabLayout, viewPager,
                (tab, position) -> tab.setText(tabTitles[position])
        ).attach();
    }

}
```

Set the adapter before calling `attach()`: `attach()` throws an `IllegalStateException` if the `ViewPager2` has no adapter yet. The mediator keeps the selected tab and the visible page in sync in both directions and recreates the tabs when the adapter's data set changes. If you later replace the `ViewPager2`'s adapter, call `detach()` and then `attach()` again.

Here's the output:

![Screen 1](https://i.imgur.com/rhRXjLIl.png)

### Configuring the TabLayout

There are many attributes you can use to customize the behavior of your `TabLayout` as shown below:

```xml
<com.google.android.material.tabs.TabLayout
    android:id="@+id/sliding_tabs"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:tabMaxWidth="0dp"
    app:tabGravity="fill"
    app:tabMode="fixed" />
```

The most important properties available are listed below:

| Name                 | Options           | Description |
| -----                | --------          | ----------- |
| `tabBackground`      | `@drawable/image` | Background applied to the tabs |
| `tabGravity`         | `fill`, `center`, `start` | Gravity of the tabs |
| `tabIndicatorColor`  | `@color/blue`     | Color of the selected-tab indicator |
| `tabIndicator`       | `@drawable/indicator` | Drawable for the indicator. To change the indicator height, set the drawable's intrinsic height (`tabIndicatorHeight` is deprecated) |
| `tabMaxWidth`        | `@dimen/tabmaxw`  | Maximum width of the tab |
| `tabMode`            | `fixed`, `scrollable`, `auto` | Small number of fixed tabs, a scrolling list, or chosen automatically |
| `tabTextColor`       | `@color/tab_text` | Color of the text on the tab. Use a color state list with a selected-state color to style the selected tab (`tabSelectedTextColor` is deprecated) |
| `tabIconTint`        | `@color/tab_icon` | Tint applied to tab icons (a color or color state list) |
| `tabInlineLabel`     | `true`, `false`   | Show the label beside the icon instead of below it |

If you have many tabs, use `app:tabMode="scrollable"` so `TabLayout` does not try to fit them all on screen at once. You can see all the available attributes and their Material 3 defaults in the [Material Components tabs documentation](https://github.com/material-components/material-components-android/blob/master/docs/components/Tabs.md) and in the library's [`attrs.xml`](https://github.com/material-components/material-components-android/blob/master/lib/java/com/google/android/material/tabs/res/values/attrs.xml).

### Styling the TabLayout

With a Material 3 theme (one that inherits from `Theme.Material3.*`), the default `Widget.Material3.TabLayout` style colors the tab indicator with your theme's `colorPrimary`, as listed in the [Material Components tabs documentation](https://github.com/material-components/material-components-android/blob/master/docs/components/Tabs.md). We can override this color by defining a custom style in `styles.xml` and then applying the style to your `TabLayout`:

```xml
<style name="MyCustomTabLayout" parent="Widget.Material3.TabLayout">
    <item name="tabIndicatorColor">#0000FF</item>
</style>
```

You can then override this style for your TabLayout:

```xml
<com.google.android.material.tabs.TabLayout
        android:id="@+id/sliding_tabs"
        style="@style/MyCustomTabLayout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />
```

If your app theme still inherits from `Theme.MaterialComponents.*`, use `Widget.MaterialComponents.TabLayout` as the parent instead. The older `Widget.Design.TabLayout` and `TextAppearance.Design.Tab` styles predate Material Components theming.

There are several other styles that can be configured for the `TabLayout`:

```xml
<style name="MyCustomTabLayout" parent="Widget.Material3.TabLayout">
    <item name="tabMaxWidth">@dimen/tab_max_width</item>
    <item name="tabIndicatorColor">?attr/colorPrimary</item>
    <item name="tabPaddingStart">12dp</item>
    <item name="tabPaddingEnd">12dp</item>
    <item name="tabTextAppearance">@style/MyCustomTabTextAppearance</item>
    <item name="tabTextColor">@color/my_tab_text_color</item>
</style>

<style name="MyCustomTabTextAppearance" parent="TextAppearance.Material3.LabelLarge">
    <item name="android:textSize">14sp</item>
</style>
```

The `tabTextColor` value above is a color state list in `res/color/my_tab_text_color.xml` that gives the selected tab its own color:

```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:color="?attr/colorPrimary" android:state_selected="true" />
    <item android:color="?attr/colorOnSurfaceVariant" />
</selector>
```

### Add Icons to TabLayout

Set each tab's icon in the same `TabLayoutMediator` callback that configures the tab. `TabLayout.Tab` has `setIcon(@DrawableRes int)` and `setIcon(Drawable)` overloads; leave out `setText()` for icon-only tabs:

```java
// In onCreate(), after setting the ViewPager2's adapter,
// in place of the TabLayoutMediator shown earlier
int[] imageResId = {
        R.drawable.ic_one,
        R.drawable.ic_two,
        R.drawable.ic_three };

new TabLayoutMediator(tabLayout, viewPager,
        (tab, position) -> tab.setIcon(imageResId[position])
).attach();
```

Sliding tabs with images:

![Slide 2](https://i.imgur.com/dYvY5NKl.jpg)

Icons are tinted by the `tabIconTint` attribute (a color or color state list, so the selected tab's icon can use a different color). For other ways to tint drawables, see [[this guide|Drawables#applying-tints-to-drawables]].

### Add Icons+Text to TabLayout

To show both an icon and a label, call both `setText()` and `setIcon()` in the callback:

```java
new TabLayoutMediator(tabLayout, viewPager, (tab, position) -> {
    tab.setText(tabTitles[position]);
    tab.setIcon(imageResId[position]);
}).attach();
```

By default the label is drawn below the icon. To place the label beside the icon, set `app:tabInlineLabel="true"` on the `TabLayout`. (Earlier versions of this guide embedded the icon in the title with a `SpannableString` and `ImageSpan`; that workaround is no longer needed.)

### Add Custom View to TabLayout

In certain cases, instead of the default tab view we may want to apply a custom XML layout for each tab. Call `setCustomView()` on the tab inside the `TabLayoutMediator` callback. If the custom layout contains a `TextView` with the ID `@android:id/text1` and an `ImageView` with the ID `@android:id/icon`, `TabLayout` fills them with the values passed to `setText()` and `setIcon()`:

```java
public class MainActivity extends AppCompatActivity {
    private final String[] tabTitles = new String[] { "Tab1", "Tab2", "Tab3" };
    private final int[] imageResId = { R.drawable.ic_one, R.drawable.ic_two, R.drawable.ic_three };

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Get the ViewPager2 and set its adapter so that it can display items
        ViewPager2 viewPager = findViewById(R.id.viewpager);
        viewPager.setAdapter(new SampleFragmentStateAdapter(this));

        // Link the TabLayout and the ViewPager2, giving each tab a custom view
        TabLayout tabLayout = findViewById(R.id.sliding_tabs);
        new TabLayoutMediator(tabLayout, viewPager, (tab, position) -> {
            tab.setCustomView(R.layout.custom_tab);
            tab.setText(tabTitles[position]);
            tab.setIcon(imageResId[position]);
        }).attach();
    }

    //...
}
```

The custom layout in `res/layout/custom_tab.xml` uses those framework IDs:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:gravity="center"
    android:orientation="horizontal">

    <ImageView
        android:id="@android:id/icon"
        android:layout_width="24dp"
        android:layout_height="24dp" />

    <TextView
        android:id="@android:id/text1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp" />

</LinearLayout>
```

Views with any other IDs are not filled in for you; look them up with `tab.getCustomView().findViewById(...)` inside the callback and set them yourself. With this you can set up any custom tab content for each page.

### Getting or Selecting the Current Page

You can get the selected tab position by calling [`getSelectedTabPosition()`](https://developer.android.com/reference/com/google/android/material/tabs/TabLayout) on the `TabLayout`, which returns the position of the currently selected tab (or `-1` if no tab is selected), or `getCurrentItem()` on the `ViewPager2`. To switch pages from code, call `viewPager.setCurrentItem(position)`, or `viewPager.setCurrentItem(position, false)` to jump without the smooth-scroll animation; the `TabLayoutMediator` updates the selected tab to match.

To react when the user changes pages, register an `OnPageChangeCallback` on the `ViewPager2`:

```java
viewPager.registerOnPageChangeCallback(new ViewPager2.OnPageChangeCallback() {
    @Override
    public void onPageSelected(int position) {
        // position is the index of the newly selected page
    }
});
```

You do not need to save and restore the selected tab yourself across screen rotation or other configuration changes. `ViewPager2` stores its current page in its own saved instance state and restores it when the activity is recreated, and `FragmentStateAdapter` saves the state of its fragments. Just keep the `android:id` on the `ViewPager2` in your layout.

## References

* <https://developer.android.com/guide/navigation/navigation-swipe-view-2>
* <https://github.com/material-components/material-components-android/blob/master/docs/components/Tabs.md>
* <https://github.com/material-components/material-components-android/blob/master/lib/java/com/google/android/material/tabs/TabLayout.java>
* <https://github.com/material-components/material-components-android/blob/master/lib/java/com/google/android/material/tabs/TabLayoutMediator.java>
* <https://github.com/material-components/material-components-android/blob/master/lib/java/com/google/android/material/tabs/res/values/styles.xml>
* <https://github.com/androidx/androidx/blob/androidx-main/viewpager2/viewpager2/src/main/java/androidx/viewpager2/adapter/FragmentStateAdapter.java>

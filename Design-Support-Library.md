## Overview

At its I/O 2015 conference, Google announced the [Design Support Library](https://android-developers.googleblog.com/2015/05/android-design-support-library.html), which brought a lot of [[material design components|Material-Design-Primer]] — including a navigation drawer view, floating labels, floating action buttons, snackbars, and a framework to tie motion and scroll events — to Android apps. In 2018 that library was superseded by [Material Components for Android](https://github.com/material-components/material-components-android) (`com.google.android.material:material`) as part of the [AndroidX migration](https://developer.android.com/jetpack/androidx/migrate), and this page now covers the successor library. The pre-AndroidX `com.android.support:design` artifact ended at version `28.0.0` and should no longer be used.

> **Compose-first note:** As announced at Google I/O 2026, the View-based Material Components for Android library is in [maintenance mode](https://github.com/material-components/material-components-android/blob/master/docs/getting-started.md) — there are no more planned feature releases, and Google now recommends [Jetpack Compose](https://developer.android.com/develop/ui/compose/first) with [Compose Material 3](https://developer.android.com/develop/ui/compose/designsystems/material3) (`androidx.compose.material3:material3`) for new UI work. The Views library still receives maintenance releases and remains the correct dependency for existing View-based apps like the ones covered in these guides.

### Features

The Material Components library provides the following key components:

1. [[FloatingActionButton|Floating-Action-Buttons]] - A round button at the bottom right denoting a primary action on your interface. Promoting key actions within a modern material design app.
2. [[TabLayout|Google-Play-Style-Tabs-using-TabLayout]] - An easier way to put tabs around a `ViewPager` which acts as sliding tabs between fragments within an app.
3. [[NavigationView|Fragment-Navigation-Drawer]] - An easier way to provide a modern navigation drawer from the left with a header and a series of navigation items.
4. [[SnackBar|Displaying-the-Snackbar]] - Shown on the bottom of the screen and contains text with an optional single action. They automatically time out after the given time length by animating off the screen.
5. [[TextInputLayout|Working-with-the-EditText#displaying-floating-label-feedback]] - Float the hint above any text field as the user is entering information and/or add a character counter.
6. [[CoordinatorLayout|Handling-Scrolls-with-CoordinatorLayout]] - Provides an additional level of control over scroll and touch events between child views.
     * [AppBarLayout](https://developer.android.com/reference/com/google/android/material/appbar/AppBarLayout) allows your toolbar and other views to react to scroll events.
     * [CollapsingToolbarLayout](https://developer.android.com/reference/com/google/android/material/appbar/CollapsingToolbarLayout) extend this to allow the toolbar to collapse as the user scrolls through a view.
     * [[Bottom Sheets|Handling-Scrolls-with-CoordinatorLayout#bottom-sheets]] to expose a sheet of material that slides up from the bottom of the screen.
7. [[Bottom Navigation Views]] for easily switching from 3 to 5 tabbed items.
8. [[Vector Drawables|Drawables#vector-drawables]] to reduce the need to include images for every density size.

Note that `CoordinatorLayout` and vector drawable support ship as separate AndroidX libraries (`androidx.coordinatorlayout` and `androidx.vectordrawable`) that the Material Components library depends on.

### Setup

Make sure the `repositories` section of your build configuration includes Google's Maven repository `google()` and `mavenCentral()`:

```gradle
repositories {
    google()
    mavenCentral()
}
```

The Material Components library depends on the AndroidX [AppCompat](https://developer.android.com/jetpack/androidx/releases/appcompat) library. If your project still uses the pre-AndroidX support libraries, check out this [[migration guide|Migrating-to-the-AppCompat-Library]]. Starting with [version 1.14.0](https://github.com/material-components/material-components-android/releases/tag/1.14.0), the required `minSdkVersion` is 23 or later (21 for releases before 1.14.0), and 1.14.0 is built against `compileSdkVersion` 35. The library's [getting started guide](https://github.com/material-components/material-components-android/blob/master/docs/getting-started.md) on the `master` branch already lists `compileSdk` 36.1 or later, so check it again when upgrading past 1.14.0:

```gradle
android {
   compileSdkVersion 35
}
```

Add these dependencies to your `app/build.gradle` file:

```gradle
dependencies {
    implementation 'androidx.appcompat:appcompat:1.8.0'
    implementation 'com.google.android.material:material:1.14.0'
}
```

Check [Google's Maven repository](https://maven.google.com/web/index.html#com.google.android.material:material) for the latest version of the library. Your activities should extend `AppCompatActivity`, and your app theme should inherit from a `Theme.Material3.*` parent (version `1.5.0` or later) to get the current [Material 3](https://m3.material.io/) component styles — see the [[Styles and Themes|Styles-and-Themes]] guide.

If you are using the [[RecyclerView|Using the RecyclerView]], [[CardView|Using the CardView]], or any other external dependencies make sure to update them. The RecyclerView for instance has features that are used with the Material Components library.

```gradle
dependencies {
    implementation 'androidx.recyclerview:recyclerview:1.4.0'
}
```

#### Adding Vector Drawable Library

Vector drawables are rasterized at compile time into PNG assets for very old devices by default. Since the Material Components library requires `minSdkVersion` 23 or later (21 for releases before 1.14.0) — and vector drawables are natively supported from API 21 — new projects generally need no extra configuration. If you support a legacy project, you can enable the AndroidX vector drawable support explicitly:

```gradle
android {
   defaultConfig {
     vectorDrawables.useSupportLibrary = true
    }
 }
```

The AndroidX libraries can also be added explicitly if needed:

```gradle
dependencies {
    implementation 'androidx.vectordrawable:vectordrawable:1.2.0' // VectorDrawableCompat
    implementation 'androidx.vectordrawable:vectordrawable-animated:1.2.0' // AnimatedVectorDrawableCompat
}
```

Check out the [[vector drawables guide|Drawables#vector-drawables]] for usage details.

#### Adding Transitions Library

The Transitions API was first introduced in Android 4.4 (KitKat) and the AndroidX library back-ports view-hierarchy animations to earlier releases. To use this library, you need to add it explicitly:

```gradle
dependencies {
    implementation 'androidx.transition:transition:1.7.0'
}
```

#### Adding Annotations Library

To leverage the [annotations library](https://developer.android.com/jetpack/androidx/releases/annotation), you can also explicitly add it to your Gradle file. Adding the [[AppCompat|Migrating-to-the-AppCompat-Library]] or Material Components library implicitly adds it:

```gradle
dependencies {
    implementation 'androidx.annotation:annotation:1.10.0'
}
```

#### Adding Percent Support Library

Earlier revisions of this page covered `PercentRelativeLayout` and `PercentFrameLayout` from the percent support library. That library is [deprecated](https://developer.android.com/jetpack/androidx/releases/percentlayout) — use [ConstraintLayout](https://developer.android.com/develop/ui/views/layout/constraint-layout) for percentage-based dimensions and complex layouts instead.

### Sample Code

If you want to see how the various components come together, check out the [Material Components catalog app](https://github.com/material-components/material-components-android/tree/master/catalog), which showcases every component in the library. The older [cheesesquare sample](https://github.com/chrisbanes/cheesesquare) demonstrates the original design support library patterns but uses the outdated pre-AndroidX support library — check the [migration guide](https://developer.android.com/jetpack/androidx/migrate) if you want to copy code from it.

### Change Log

For changes and the latest versions of the library, visit the official [releases page](https://github.com/material-components/material-components-android/releases). For the AndroidX libraries, see the [versions page](https://developer.android.com/jetpack/androidx/versions). Remember that AndroidX and `com.google.android.material` replaced all of the old support libraries.

## References
* <https://github.com/material-components/material-components-android>
* <https://github.com/material-components/material-components-android/blob/master/docs/getting-started.md>
* <https://developer.android.com/jetpack/androidx>
* <https://developer.android.com/jetpack/androidx/migrate>
* <https://android-developers.googleblog.com/2018/05/hello-world-androidx.html>
* <https://m3.material.io/develop/android/mdc-android>
* <https://android-developers.googleblog.com/2015/05/android-design-support-library.html>

## Overview

Navigation between views is an important part of any application. Modern Android apps typically combine the [Jetpack Navigation component](https://developer.android.com/guide/navigation) — the Google-recommended framework for handling navigation in both Views and Jetpack Compose — with one or more of the top-level navigation patterns described below:

 * **[Jetpack Navigation component](https://developer.android.com/guide/navigation)** - The recommended framework for moving between destinations. Centralizes back-stack handling, deep links, predictive back, and animations, and ships with first-party support for navigation drawers and bottom navigation. There are two flavors: [Navigation Compose](https://developer.android.com/develop/ui/compose/navigation) for Compose UIs and `navigation-fragment` / `navigation-ui` for View/Fragment UIs.
 * **[Bottom Navigation](https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns)** - A persistent bar at the bottom of the screen with 3–5 top-level destinations. This is now the most common primary navigation pattern on compact screens and is documented as "[navigation bar](https://m3.material.io/components/navigation-bar/overview)" in Material 3. See [[Bottom Navigation Views]] for an implementation walkthrough.
 * **[Navigation Drawer](https://developer.android.com/develop/ui/views/components/menus/drawer)** - A vertical menu that slides in from the side, suitable for apps that need to expose more than ~5 top-level destinations.
 * **[Swipe Views](https://developer.android.com/develop/ui/views/animations/screen-slide-2)** - Lateral paging between sibling screens (typically with [ViewPager2](https://developer.android.com/develop/ui/views/animations/screen-slide-2) or `HorizontalPager` in Compose), often combined with tabs.
 * **[Tabs](https://m3.material.io/components/tabs/overview)** - A secondary navigation layer used to group related sibling content within a destination.
 * **Screen Map** - A landing screen of buttons or cards that lead into different sections of the app, useful for hierarchical descendant navigation.
 * **ActionBar Tabs** - Tabs hosted directly in the ActionBar. **Deprecated** since API 21; use Material tabs or a navigation bar instead.

The specifics for how to implement these can be found in the various links above and in the sections below.

### Jetpack Navigation Component

The Jetpack Navigation component is the current Google-recommended way to wire destinations together. It models your app's screens as a navigation graph and provides a single `NavController` that owns the back stack, deep links, animated transitions, and (on Android 13+) [predictive back animations](https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture).

For Compose UIs, add `androidx.navigation:navigation-compose` (2.8.0+) and declare destinations as [type-safe routes](https://developer.android.com/guide/navigation/design/type-safety). Type-safe routes also require the [Kotlin Serialization Gradle plugin](https://kotlinlang.org/docs/serialization.html) (`org.jetbrains.kotlin.plugin.serialization`) and the `org.jetbrains.kotlinx:kotlinx-serialization-json` runtime dependency so the `@Serializable` annotation resolves:

```kotlin
@Serializable data class Profile(val id: String)

NavHost(navController, startDestination = Profile(id = "me")) {
    composable<Profile> { backStackEntry ->
        val profile = backStackEntry.toRoute<Profile>()
        ProfileScreen(id = profile.id)
    }
}
```

If you are on an older Navigation version or do not want to pull in `kotlinx-serialization`, you can still declare destinations with string routes — e.g. `composable("profile/{id}") { backStackEntry -> ProfileScreen(id = backStackEntry.arguments?.getString("id").orEmpty()) }` — and switch to type-safe routes when you upgrade.

For View/Fragment UIs, use `androidx.navigation:navigation-fragment` and `navigation-ui` together with a `NavHostFragment` and an XML navigation graph. The same `NavController` API integrates directly with [`BottomNavigationView`](https://developer.android.com/reference/com/google/android/material/bottomnavigation/BottomNavigationView), [`NavigationView`](https://developer.android.com/reference/com/google/android/material/navigation/NavigationView), and the toolbar via the `navigation-ui` helpers.

Google is also iterating on a [Navigation 3](https://developer.android.com/guide/navigation/navigation-3) library purpose-built for Compose; for production apps today, the stable `navigation-compose` / `navigation-fragment` artifacts under the standard Navigation component remain the recommended choice.

### Bottom Navigation

A [bottom navigation bar](https://m3.material.io/components/navigation-bar/overview) displays 3–5 top-level destinations as icons (with optional labels) along the bottom of the screen. It is the default primary navigation pattern recommended by Material 3 for compact-width devices, and translates to a [navigation rail](https://m3.material.io/components/navigation-rail/overview) on larger screens.

For Views, use [`BottomNavigationView`](https://developer.android.com/reference/com/google/android/material/bottomnavigation/BottomNavigationView) from the Material Components library and bind it to your `NavController` with `BottomNavigationView.setupWithNavController(navController)`. See [[Bottom Navigation Views]] for a full walkthrough.

For Compose, use [`NavigationBar`](https://developer.android.com/develop/ui/compose/components/navigation-bar) together with `NavHost`. For apps that need to adapt between phones, foldables, and tablets, [`NavigationSuiteScaffold`](https://developer.android.com/reference/kotlin/androidx/compose/material3/adaptive/navigationsuite/package-summary) automatically switches between a bottom navigation bar, navigation rail, and permanent drawer based on the window size class.

### Swiping Views

Check out the [[ViewPager with FragmentPagerAdapter]] cliffnotes for more details of how to add swipe-able views as a form of navigation. We can use a [[tab indicator|Sliding-Tabs-with-PagerSlidingTabStrip]] to display tabs on top of a swiping view. For new code, prefer [`ViewPager2`](https://developer.android.com/develop/ui/views/animations/screen-slide-2) on the View side and `HorizontalPager` on the Compose side.

### Navigation Drawer

To create a basic navigation drawer that toggles between displaying different fragments, check out the
[[Fragment Navigation Drawer]] cliffnotes. For more details about creating a custom drawer, see the official [navigation drawer](https://developer.android.com/develop/ui/views/components/menus/drawer) and [Compose drawer](https://developer.android.com/develop/ui/compose/components/drawer) docs.

### ActionBar Tabs

Check out the [[ActionBar Tabs|ActionBar Tabs with Fragments#fragments-and-tabs]] cliffnotes for more details of how to add ActionBar tabs to your Activity. Note that **ActionBar Tabs is deprecated** since Android API 21; new code should use Material [tabs](https://m3.material.io/components/tabs/overview) or a [navigation bar](https://m3.material.io/components/navigation-bar/overview) instead.

## References

 * <https://developer.android.com/guide/navigation>
 * <https://developer.android.com/develop/ui/compose/navigation>
 * <https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns>
 * <https://m3.material.io/components/navigation-bar/overview>
 * <https://developer.android.com/reference/com/google/android/material/bottomnavigation/BottomNavigationView>

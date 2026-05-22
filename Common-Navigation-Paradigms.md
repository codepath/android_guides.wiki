## Overview

Navigation between screens is a core part of any Android app. Google's recommended framework for app navigation is the [Jetpack Navigation component](https://developer.android.com/guide/navigation), which provides a single API for moving between destinations whether they are implemented as Fragments, Activities, or Jetpack Compose composables. The Navigation component handles the back stack, deep linking, Up/back behavior (including predictive back), and integration with the usual top-level UI containers like the navigation drawer and the bottom navigation bar. In a Compose-first app the same library is consumed as [`navigation-compose`](https://developer.android.com/develop/ui/compose/navigation), which lets you declare a `NavHost` of composable destinations and pass type-safe routes using Kotlin serialization.

Within that framework, the **UI patterns** users actually see for switching between top-level destinations are:

 * **[Navigation bar (bottom navigation)](https://m3.material.io/components/navigation-bar/overview)** – A bar pinned to the bottom of the screen showing 3–5 top-level destinations. This is the default top-level navigation pattern on phones in Material Design 3. See [[Bottom Navigation Views]] for the View-based implementation and the official [Compose navigation bar guide](https://developer.android.com/develop/ui/compose/components/navigation-bar).
 * **Navigation drawer** – A vertical menu that slides in from the side, typically used when there are more top-level destinations than a navigation bar can fit, or on larger screens. See [[Fragment Navigation Drawer]] for the View-based implementation.
 * **Tabs and swipe views** – Horizontally paged content for sibling screens at the same level of hierarchy. Implemented with [`ViewPager2`](https://developer.android.com/develop/ui/views/animations/screen-slide-2) plus `TabLayout` in the View system, or [`HorizontalPager`](https://developer.android.com/develop/ui/compose/layouts/pager) plus `TabRow` in Compose.
 * **[App bar (Toolbar)](https://developer.android.com/develop/ui/views/components/appbar)** – Provides the app title, contextual actions, and the Up button. The AndroidX `Toolbar` widget replaces the legacy framework `ActionBar`. See [[Using the App Toolbar]].
 * **Screen map (button-based navigation)** – A landing screen of buttons or cards that lead to feature areas. Still common for home/dashboard screens, but rarely the primary top-level pattern in modern apps.

> **Heads up**: ActionBar navigation tabs have been deprecated since Android 5.0 (API 21). For tabbed UI today, use `TabLayout` with `ViewPager2` in the View system, or `TabRow` with `HorizontalPager` in Compose. See [[ActionBar Tabs with Fragments]] only for legacy context.

### Bottom navigation

A `BottomNavigationView` (Views) or `NavigationBar` composable (Compose) is the recommended pattern for switching between 3–5 sibling top-level destinations on compact screens. Both integrate directly with the Navigation component via `NavController` so selection state and the back stack stay in sync. See [[Bottom Navigation Views]] for a step-by-step example.

### Navigation drawer

To create a basic navigation drawer that toggles between fragments, check out the [[Fragment Navigation Drawer]] cliffnotes. In Compose, the equivalent is `ModalNavigationDrawer`. Combined with the Navigation component, drawer item clicks call `navController.navigate(...)` to swap the destination shown in the `NavHost`.

### Tabs and swipe views

Check out the [[ViewPager with FragmentPagerAdapter]] cliffnotes for swipe-able views in the View system, and the [[Sliding Tabs with PagerSlidingTabStrip|Sliding-Tabs-with-PagerSlidingTabStrip]] page for a tab indicator on top. The current AndroidX widget is [`ViewPager2`](https://developer.android.com/develop/ui/views/animations/screen-slide-2); the older `ViewPager` is in maintenance mode. In Compose, use [`HorizontalPager`](https://developer.android.com/develop/ui/compose/layouts/pager) with `TabRow`.

### App bar

The [Toolbar](https://developer.android.com/develop/ui/views/components/appbar) (formerly the framework ActionBar) hosts the app title, contextual actions, and the Up button. See [[Using the App Toolbar]]. The Navigation component's `NavigationUI` helpers wire the Toolbar's title and Up button to the current destination automatically.

## References

 * <https://developer.android.com/guide/navigation> – Jetpack Navigation component overview
 * <https://developer.android.com/develop/ui/compose/navigation> – Navigation in Jetpack Compose
 * <https://m3.material.io/components/navigation-bar/overview> – Material Design 3 navigation bar
 * <https://developer.android.com/develop/ui/compose/components/navigation-bar> – Navigation bar composable in Compose
 * <https://developer.android.com/develop/ui/views/components/appbar> – App bar / Toolbar guide
 * <https://developer.android.com/develop/ui/views/animations/screen-slide-2> – Swipe views with ViewPager2
 * <https://developer.android.com/develop/ui/compose/layouts/pager> – Pager in Jetpack Compose

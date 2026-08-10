## Overview

When learning Android app development, one of the most important topics to understand is how to create delightful mobile interfaces and interactions. This means understanding the conventions within the Android universe, common style guidelines, patterns, etc.

The current design system for Android is **Material Design 3** (also known as "Material You"), documented at [m3.material.io](https://m3.material.io/). Material Design originally shipped with Android 5.0 in 2014; Material Design 3 is the current version, and Jetpack Compose ships an implementation of it out of the box. In 2025 Google expanded the system with **Material 3 Expressive**, which the official Compose documentation describes as "an expansion of Material Design 3, including research-backed updates to theming, components, motion, typography, and more" that "complements the Android 16 visual style and system UI".

### Guidelines

There are two complementary official resource hubs, and it is worth knowing which one answers which kind of question:

* [Design for Android](https://developer.android.com/design) - Google's Android design hub. Covers platform-specific guidance: system bars, adaptive layouts, widgets, and per-form-factor guides (mobile, Wear OS, TV, cars, XR).
* [Material Design 3](https://m3.material.io/) - The design system itself: foundations, styles, and component-by-component specs that apply across platforms.

#### Material Design 3

Material Design 3 is an open-source design system of guidelines, components, and tools. Check the following resources for details:

* [Get started with M3](https://m3.material.io/get-started) - Orientation to the design system
* [Foundations](https://m3.material.io/foundations) - Accessibility, adaptive design, and interaction fundamentals
* [Styles](https://m3.material.io/styles) - Color, typography, icons, elevation, motion, and shape
* [Components](https://m3.material.io/components) - Specs and usage guidance for every Material component
* [M3 Expressive](https://m3.material.io/blog/building-with-m3-expressive) - Announcement of the expressive expansion of M3

To implement Material Design 3 in an app, see [Material Design 3 in Compose](https://developer.android.com/develop/ui/compose/designsystems/material3) for Jetpack Compose, or [Material Design for Views](https://developer.android.com/develop/ui/views/theming/look-and-feel) if you are working with XML layouts and the Material Components for Android (MDC) library.

#### Design for Android

Beyond the design system, Google publishes Android-specific design guides under the [mobile design hub](https://developer.android.com/design/ui/mobile):

* [System bars](https://developer.android.com/design/ui/mobile/guides/foundations/system-bars) - Status bar and navigation bar behavior, including edge-to-edge layouts
* [Layout basics](https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-basics) - Structuring screens with Material's layout guidance
* [Accessibility](https://developer.android.com/design/ui/mobile/guides/foundations/accessibility) - Designing apps that everyone can use
* [Material components on Android](https://developer.android.com/design/ui/mobile/guides/components/material-overview) - How the Material component catalog maps onto Android apps

#### Color Schemes

Material Design 3 builds color themes from a small set of source colors, and on Android 12+ supports **dynamic color**, which derives the app's palette from the user's wallpaper. Check out these resources:

* [M3 color system](https://m3.material.io/styles/color/overview) - Color roles, tonal palettes, and dynamic color
* [Color on Android](https://developer.android.com/design/ui/mobile/guides/styles/color) - Android-specific color guidance
* [Material Theme Builder](https://material-foundation.github.io/material-theme-builder/) - Official tool for generating a complete M3 color scheme from a source color and exporting it for Compose or Views

#### Typography

Check out the [M3 typography guide](https://m3.material.io/styles/typography/overview) to understand the Material type scale (display, headline, title, body, and label styles). For custom fonts, browse [Google Fonts](https://fonts.google.com/) and use Android's built-in [downloadable and XML font support](https://developer.android.com/develop/ui/views/text-and-emoji/downloadable-fonts) — no third-party library is needed anymore.

#### Iconography

An icon is any graphic that takes up a small portion of screen real estate and provides a quick, intuitive representation of an action, a status, or an app. To get started, check out the [M3 icon guidance](https://m3.material.io/styles/icons/overview). For actual icons to use:

* [Material Symbols](https://fonts.google.com/icons) - Google's official icon set, with variable weight, fill, and optical size
* [Pictogrammers Material Design Icons](https://pictogrammers.com/library/mdi/) - Large community-maintained icon library in the Material style

#### Adaptive Layouts

Android powers phones, tablets, foldables, and more, in a wide variety of screen sizes and form factors. Modern guidance goes beyond stretching layouts — apps are expected to adapt their navigation and content structure to the window size. Check out the following resources:

* [Build adaptive apps](https://developer.android.com/develop/adaptive-apps) - Developer hub for adaptive layouts, window size classes, and foldable support
* [M3 adaptive design](https://m3.material.io/foundations/adaptive-design/overview) - Design-side guidance for adapting Material layouts

### Common Patterns

There are a handful of common UI patterns that are integrated into almost every app. When you are building Android screens, it's essential you adhere to these common pattern guides. The most important ones are listed below:

* [Navigation design](https://developer.android.com/guide/navigation/design) - Principles of navigation, back-stack behavior, and deep links
* [App bars](https://m3.material.io/components/app-bars/overview) - Top app bars for branding, titles, and actions (the successor of the ActionBar)
* [Navigation drawer](https://m3.material.io/components/navigation-drawer/overview) - The panel that slides in from the leading edge to show the app's main destinations
* [Gestures](https://m3.material.io/foundations/interaction/gestures) - How users interact with screen elements by touch
* [Predictive back](https://developer.android.com/design/ui/mobile/guides/patterns/predictive-back) - The back-gesture experience that lets users preview where the back gesture will take them
* [Notifications](https://developer.android.com/design/ui/mobile/guides/home-screen/notifications) - Keeping the user informed about events such as new messages

Following these and related guides explains in detail how to create consistent and delightful mobile apps.

### Benchmarking

One of the best ways to understand the best practices and patterns for app design is benchmarking other popular applications on the platform. Use a variety of popular, well-designed apps on a real device, and check out curated galleries:

* [Android design gallery](https://developer.android.com/design/ui/gallery) - Google's own gallery of app designs across screen sizes and form factors
* [Mobbin](https://mobbin.com/) - Large searchable library of real app screenshots, organized by pattern and flow

Using the resources above helps build up an intuitive understanding of how to design different UIs in your apps.

### Wireframing

When developing a mobile application, there are a few stages you will probably go through during an agile development method. First, you decide on the core value of the app and determine the key user scenarios. From there, it is helpful to begin identifying and sketching the different distinct user interfaces and user interactions for the app.

The simplest way you can wireframe is by creating low-fidelity sketches on paper by hand. For digital wireframes and mockups, the following tools are widely used:

* [Figma](https://www.figma.com/) - The de facto standard for UI design; Google publishes an official [Android UI Kit](https://goo.gle/android-ui-kit) with Material 3 components ready to drag into mockups
* [Balsamiq](https://balsamiq.com/) - Popular tool focused on deliberately low-fidelity wireframes
* [FluidUI](https://www.fluidui.com/) - Online wireframing and prototyping tool with mobile component libraries

## References

* [Material Design 3](https://m3.material.io/) - Official design system site
* [Design for Android](https://developer.android.com/design) - Google's Android design hub
* [Material Design 3 in Compose](https://developer.android.com/develop/ui/compose/designsystems/material3) - Implementation guide for Jetpack Compose
* [Build adaptive apps](https://developer.android.com/develop/adaptive-apps) - Adaptive layout developer guide
* [Android design gallery](https://developer.android.com/design/ui/gallery) - Design inspiration from Google

## Overview

Android Studio ships with a built-in [Profiler](https://developer.android.com/studio/profile) that covers most day-to-day profiling needs — CPU, memory, network, and power. The standalone tools that used to fill this role are gone: [Traceview is deprecated](https://developer.android.com/studio/profile/traceview) in favor of the CPU profiler, [Hierarchy Viewer is deprecated](https://developer.android.com/studio/profile/hierarchy-viewer) in favor of the Layout Inspector, and the Android Device Monitor (`monitor`) was [deprecated in Android Studio 3.1 and removed in Android Studio 3.2](https://developer.android.com/studio/profile/monitor). Start with these tools:

* [Android Studio Profiler](https://developer.android.com/studio/profile) - Record system traces, capture heap dumps, track Java/Kotlin allocations, and inspect network traffic and power usage from within the IDE.
* [Layout Inspector](https://developer.android.com/studio/debug/layout-inspector) - Inspect your app's view hierarchy at runtime.
* [System tracing with Perfetto](https://developer.android.com/topic/performance/tracing) - Platform-wide tracing tool introduced in Android 10; recommended over the legacy `systrace` command for devices running Android 10 and higher.
* [Profiling GPU Rendering](https://developer.android.com/topic/performance/rendering/inspect-gpu-rendering#profile_rendering) - Quick visual representation of how much time it takes to render the frames of a UI window relative to the 16-ms-per-frame benchmark.
* [Visualizing Overdraw](https://developer.android.com/topic/performance/rendering/inspect-gpu-rendering#debug_overdraw) - Shows on the device where an app might be doing more rendering work than necessary, helping you see where you might be able to reduce rendering overhead.
* [LeakCanary](https://square.github.io/leakcanary/) - Library for finding memory leaks easily.
* [Batterystats and Battery Historian](https://developer.android.com/topic/performance/power/setup-battery-historian) - Shows where and how processes are drawing current from the battery, visualized on a timeline. Note that the [Battery Historian repository](https://github.com/google/battery-historian) was archived in December 2022.
* [App performance overview](https://developer.android.com/topic/performance/overview) - Google's hub for app performance improvement guidance.
* [Profiling Android Apps - Performance Tuning](https://www.youtube.com/watch?v=88nwiiVTh5w)
* [Vogella Android Analysis Tools](https://www.vogella.com/tutorials/AndroidTools/article.html)
* [Apptim: Free Tool to Profile and Visualize App Performance](https://www.apptim.com/)

## Optimizing Performance

Check out the following links regarding optimizing performance:

* [[Layout Performance|Constructing-View-Layouts#optimizing-layout-performance]]
* [[ViewHolder with ListView|Using-an-ArrayAdapter-with-ListView#improving-performance-with-the-viewholder-pattern]]
* [Drawables and Bitmaps](https://developer.android.com/develop/ui/views/graphics)
* [Caching Bitmaps](https://developer.android.com/topic/performance/graphics/cache-bitmap)
* [App Performance Guidance](https://developer.android.com/topic/performance/overview)
* [Managing App Memory](https://developer.android.com/topic/performance/memory)
* [Layout Performance Guide](https://developer.android.com/develop/ui/views/layout/improving-layouts)
* [Keeping Your App Responsive](https://developer.android.com/topic/performance/anrs/keep-your-app-responsive)

## Memory Management

* [Capture a heap dump](https://developer.android.com/studio/profile/capture-heap-dump) - Official Android Studio guide; its "Find memory leaks" section covers the **Show activity/fragment leaks** filter and common leak causes such as long-lived `Activity`/`Context` references.
* [Memory Performance 101 Video](https://www.youtube.com/watch?v=OrLEoIsMIAc)

## References

* [Top Android performance problems](https://www.androidauthority.com/top-android-performance-problems-666234/)
* [FlatBuffers in Android](https://frogermcs.github.io/flatbuffers-in-android-introdution/)
* [Android Performance Patterns Video Series](https://www.youtube.com/playlist?list=PLWz5rJ2EKKc9CBxr3BVjPTPoDPLdPIFCE)
* [Reducing Overdraw: Optimizing Layouts in Android](https://riggaroo.dev/optimizing-layouts-in-android-reducing-overdraw/)
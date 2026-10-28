## Overview

There are many production tools that are used to simplify the development of Android apps by providing easy analytics, metrics and crash reporting. Here are a few of the best providers for each category.

### Analytics

These are the best mobile analytics reporting tools:

* [Mixpanel](https://mixpanel.com/help/reference/android) - Strong app analytics platform
* [Google Analytics for Firebase](https://firebase.google.com/docs/analytics/android/get-started) - Google's current Android analytics SDK (`com.google.firebase:firebase-analytics`). The older Google Analytics for Android SDK docs covered Universal Analytics, which [sunset on July 1, 2024](https://developers.google.com/analytics/devguides/collection/android/?csw=1).
* [Countly](https://count.ly/resources/installation/android) - New open-source mobile analytics
* [Flurry](http://www.flurry.com/solutions/analytics) - Tracks users and time spent on app
* [Localytics](http://www.localytics.com/) - All-in-one analytics platform for mobile

### Crash Reporting

These are the best crash reporting tools:

* [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics) - Google's crash reporter for Android. It replaced the retired Firebase Crash Reporting product (whose docs now redirect to Crashlytics) and the Fabric-era Crashlytics SDK, whose [final upgrade deadline was November 15, 2020](https://firebase.blog/posts/2020/10/its-time-to-upgrade-to-new-firebase/) before Google shut it down. See [[Crash Reporting with Crashlytics|Crash-Reporting-with-Crashlytics]].
* [New Relic for Android](https://docs.newrelic.com/docs/mobile-apps/android-installation-and-configuration) - Crash reporting and performance optimization
* [HockeyApp](https://support.hockeyapp.net/kb/client-integration-android-other-platforms/hockeyapp-for-android-sdk) - **Retired.** The [HockeySDK for Android repository](https://github.com/bitstadium/HockeySDK-Android) states that "HockeyApp was retired and the SDKs are deprecated" in favor of Visual Studio App Center, which Microsoft in turn [scheduled for retirement on March 31, 2025](https://learn.microsoft.com/en-us/appcenter/retirement) (with Analytics & Diagnostics support extended to the end of March 2027).
* [Rollbar](https://rollbar.com/docs/notifier/rollbar-android/) - Robust crash reporting

### Feedback and Bug Reporting

* [Luciq](https://luciq.ai/) (formerly Instabug) - In-App Feedback and Bug Reporting

### OTA Builds

These are the best tools for distributing beta builds for your apps:

* [BuddyBuild](https://buddybuild.com) - **No longer available for Android.** The domain now redirects to Apple's [Xcode Cloud](https://developer.apple.com/xcode-cloud/), a CI/CD service "designed expressly for Apple developers".
* [TestFairy](http://blog.testfairy.com/testflight-sdk-users-welcome-to-testfairy/) - Complete Testflight Replacement
* [Appaloosa.io](https://www.appaloosa-store.com/app-beta-testing) - Simple and secure OTA app distribution 
* [DeployGate](https://deploygate.com/docs/sdk) - Painless OTA distribution for apps
* [HockeyApp](https://hockeyapp.net) - **Retired** (see the Crash Reporting entry above). Microsoft's [App Center retirement notice](https://learn.microsoft.com/en-us/appcenter/retirement) recommends Google Play Console test releases for distributing Android test builds.

### Push Messaging

These are the best services for easy push messaging:
  
* [Mixpanel Push](https://mixpanel.com/docs/people-analytics/android-push)
* [PushBots](https://pushbots.com/)
* [Pushover](https://pushover.net/)

### A/B Testing

These are the best A/B testing services:

* [Optimizely](http://optimizely.com/mobile)
* [Apptimize](http://apptimize.com/)
* [Arise](http://arise.io/)
* [Splitforce](https://www.splitforce.com)
* [Leanplum](https://www.leanplum.com/)
* [Taplytics](https://taplytics.com/)
* [Darkly](https://launchdarkly.com/) - real-time feature flag management

### Device Testing

These are the best resources for testing your app across multiple real and emulated devices. 

* [TestObject](http://testobject.com) - New site for scheduled or manual black box testing of Android apps or mobile web sites. Allows testing on real devices.
* [SauceLabs](https://saucelabs.com/) - Test native mobile apps on a variety of iOS & Android emulator configurations.
* [Firebase Test Lab](https://firebase.google.com/docs/test-lab) (formerly Google Cloud Test Lab) - Cloud-based testing on real and virtual devices hosted in a Google data center. **Deprecated:** Firebase states that Test Lab "will be fully shut down on September 30, 2027" and recommends migrating to the Developer Device Platform on Google Cloud.

### Performance

* [Monkop](https://www.monkop.com/) - Get detailed analysis about performance, security and functionality of your Android apps.

## Necessary steps

1. Remove Log method calls
2. Digitally sign and export the app
3. Sign up for a Publisher Account on Google Play
4. Upload APK and enter application details

> **Target API level:** Google Play enforces a rolling minimum `targetSdkVersion`. Effective August 31, 2026, **new apps and app updates must target Android 16 (API level 36) or higher** (Wear OS and Android Automotive OS apps must target API 35; Android TV and Android XR apps must target API 34). Existing apps must target API 35 or higher to remain discoverable to new users on newer devices. Developers can [request an extension to November 1, 2026](https://support.google.com/googleplay/android-developer/answer/11926878) via the Play Console. See [Meet Google Play's target API level requirement](https://developer.android.com/google/play/requirements/target-sdk) for the current policy.

> **App format:** Google Play has required the [Android App Bundle (`.aab`)](https://developer.android.com/guide/app-bundle) format for new apps since August 2021. The Generate Signed APK flow described below produces an APK; for Play Store distribution use **Build → Generate Signed Bundle / APK** and select **Android App Bundle**.


### Disable Log calls

To avoid deleting all the log calls manually, Android Studio provides tools to do so easily. 
By configuring [[Proguard|Configuring-Proguard]], statements to strip calls to any of the Log methods can be added.

Firstly, Proguard needs to be enabled in the module's `build.gradle` file. Also, change the standard default proguard settings file to `proguard-android-optimize.txt`, which is better suited for optimizing the apk file.


```groovy
buildTypes {
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
```

Next, add the following lines to the `proguard-rules.pro` file:

```proguard
-assumenosideeffects class android.util.Log {
    public static boolean isLoggable(java.lang.String, int);
    public static int v(...);
    public static int i(...);
    public static int w(...);
    public static int d(...);
    public static int e(...);
}
```
This option for Proguard is only applicable when optimizing and will remove all the listed methods.

**Note:** It is possible to publish an app without this step, but it's highly recommended to do it for performance reasons.

**Note:** When logging sensitive information, it is needed to use another method to remove the strings that are actually logged in the log methods.

### Generate release ready apk
Digitally signing and exporting is easier than it sounds, using the wizard built into Android Studio.

To make use of it, click Generate Signed APK under Build menu.

![](https://i.imgur.com/mf91VDf.png)

Select the module that has the app code, if prompted to do so.

Create a new key store if first time. Else, skip. 

The key store holds the private digital key needed to sign the application. Store it in a common location, for further use. 

Provide an Alias for the key in the key store and enter its validity in number of years.

Fill in at least one field of the certificate's organizational details.

![](https://i.imgur.com/rH4kjv1.png)

Pick desired key from key store or create a new one.

![](https://i.imgur.com/h2wGaKW.png)

Finally, pick the folder in which the apk file will be saved. Make sure the Build Type is set to release.

![](https://i.imgur.com/uWvSJ9x.png)

**Note:** Same key store is needed to sign updates for the same app.
**Note:** For different apps a new keystore could be generated every time, but the recommended approach is to generate one key store per developer/organization and then sign all apps with the same key store.
**Note:** Remember your password and the keystore location.

### Become a Publisher

[Here](http://developer.android.com/distribute/googleplay/start.html) you can find a useful checklist of all the steps required to sign up for a publisher account.

At the same page you can also find instructions on **Setting Up a Google Wallet Merchant Account**, if there's the case of selling apps, providing in app purchases or subscriptions. 
 
1. Go to the [Google Play Console](https://play.google.com/console/) which enables developers to easily publish and distribute their applications.
2. Enter basic information about your developer identity.
3. Read and accept the Developer Distribution Agreement for your country or region.
4. Pay the $25 USD registration fee.
5. Confirm verification by e-mail.

### Developer console

This is the place to manage the (un)published apps. There is the possibility to get everything ready in a draft status before actually publishing the application.

[This](http://developer.android.com/distribute/tools/launch-checklist.html) is another very important checklist to help understand the publishing process and determine which steps were left out.

### Automating Play Store publishing

See [[Automating Publishing to the Play Store]] for an advanced tutorial about streamlining the process for pushing your updates.

## References

* <http://developer.android.com/tools/publishing/publishing_overview.html>
* <http://developer.android.com/distribute/googleplay/start.html>
* <http://developer.android.com/distribute/tools/launch-checklist.html>
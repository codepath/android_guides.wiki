## Overview

The instructions below apply to the open source version of Parse, not hosted Parse.   There are two parts to setting up Parse for push notifications.  First, you need to make sure your Parse server is setup properly.  Second, you need to add support with changes to your Android application.

### Parse Server Setup

Make sure to take a look at [[Configuring a Parse Server]] to understand how to setup your own self-hosted Parse server.  If a server has already been setup and configured properly to support Firebase Cloud Messaging (FCM), you can skip this section.

#### Obtain a Firebase service account key

First, you will need a Firebase **service account key**, which the Parse server uses to authenticate against the FCM HTTP v1 API.  In the [Firebase console](https://console.firebase.google.com/), create (or select) your project, then download the service account key JSON file as described in the [Parse Server Push Adapter docs](https://github.com/parse-community/parse-server-push-adapter#android-push-options).  You do not need to implement the rest of Firebase's own setup flow because Parse provides much of the code to handle FCM registration for you.  Note that the older FCM *legacy* server keys (the `FCM_API_KEY` / `apiKey` config this guide used to describe) stopped working when Google decommissioned the legacy FCM API in June 2024 — see the [adapter's migration notes](https://github.com/parse-community/parse-server-push-adapter#migration-to-fcm-http-v1-api-june-2024).

#### Update Parse Server Config

Modify your `index.js` to add support for FCM by pointing the push configuration at the service account key file, per the [Parse Server Push Adapter docs](https://github.com/parse-community/parse-server-push-adapter#android-push-options):

```javascript
const pushConfig = {
  android: {
    firebaseServiceAccount: __dirname + '/firebase.json'
  }
};
```

You need to pass this configuration to the instantiation of the Parse server:

```javascript
var api = new ParseServer({
          // other variables here
              push: pushConfig,
          });
```

#### Setup environment variables

If you are deploying the server to a hosting platform, make sure the following configuration is in place:

   * Provide the service account credentials from the previous step.  If your platform makes file-based secrets awkward, `firebaseServiceAccount` can instead be [set to an object](https://github.com/parse-community/parse-server-push-adapter#google-cloud-service-account-key) with `projectId`, `clientEmail`, and `privateKey` fields, which you can populate from environment variables.

   * Confirm the `SERVER_URL` environment variable is set to the URL and Parse mount location (i.e. `https://yourappname.example.com/parse`).  

   * Verify that `cloud/main.js` is the default value of `CLOUD_CODE_MAIN` environment variable.  

#### Add Parse Cloud Code

Modify [cloud/main.js](https://github.com/codepath/parse-server-example/blob/master/cloud/main.js) yourself to add custom code to send Push notifications.  See the "Cloud Functions" section of the [Parse Cloud Code guide](https://docs.parseplatform.org/cloudcode/guide/) and the "Queries" section of the [Parse JavaScript guide](https://docs.parseplatform.org/js/guide/) to see what types of queries can be performed. Also take a look at the "Push Notifications" section of the [Parse Server guide](https://docs.parseplatform.org/parse-server/guide/) about the types of push data that can be sent.  Finally, see [these examples](https://github.com/parse-community/parse-server/issues/401#issuecomment-183767065) for other ways of sending too.  

#### Redeploy Code

Next, redeploy the code.  If you are using Heroku, you need to connect your own forked repository and redeploy.  

<img src="https://i.imgur.com/OmxXc6s.png"/>

### Parse Client Setup

Before getting started, make sure you have Google Play installed on the emulator or device, since push notifications via [Firebase Cloud Messaging](Google-Cloud-Messaging) will only work for devices and emulators that have Google Play installed.

Also verify that you have added the Parse Client SDK as shown in [[this guide|Building-Data-driven-Apps-with-Parse#setup]].   The current [Parse-SDK-Android](https://github.com/parse-community/Parse-SDK-Android) (4.4.0 at the time of writing) is distributed through [JitPack](https://jitpack.io), so make sure the JitPack repository is declared:

```gradle
repositories {
  maven { url 'https://www.jitpack.io' }
}
```

Extract out the Parse version used since the `fcm` module version must match the Parse SDK:

```gradle
ext {
  parseVersion = "4.4.0"
}
```

You will then need to add the `fcm` module alongside the core SDK:

```gradle
dependencies {
  implementation "com.github.parse-community.Parse-SDK-Android:parse:$parseVersion"
  // Add this line
  implementation "com.github.parse-community.Parse-SDK-Android:fcm:$parseVersion"
}
```

### Firebase setup

Make sure to create a Firebase app at https://console.firebase.google.com.  Click on the option to add Firebase to your Android app:

<img src="https://imgur.com/pSDOxFt.png" height=350 />

Enter an Android package name (i.e. `com.codepath.pushtest`) used and download the `google-services.json` file. Add it to your app/ dir (see these [docs](https://developers.google.com/android/guides/google-services-plugin#adding_the_json_file) more information.)

<img src="https://imgur.com/T4hU5J7.png" width=650 />

Verify the applicationId in your `AndroidManifest.xml` matches the package name defined for your Firebase app.

#### Create a service listening for push notifications

Listen for Firebase push notification messages and decode them in the format that the Parse Server sends.  `ParseFirebaseMessagingService` also handles token registration: Firebase delivers new and refreshed registration tokens to its `onNewToken()` callback, and the service automatically sends the updated device token to the Parse server.  (The `ParseFirebaseInstanceIdService` / `com.google.firebase.INSTANCE_ID_EVENT` registration that earlier versions of this guide described was removed along with Firebase's deprecated Instance ID API — this one service is all that's needed now, per the [Parse FCM module docs](https://github.com/parse-community/Parse-SDK-Android/blob/master/fcm/README.md).)

```xml
<application>
  <service
    android:name="com.parse.fcm.ParseFirebaseMessagingService">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT"/>
    </intent-filter>
  </service>
</application>
```

#### Listen for Parse Push events

Add the ParsePushBroadcast Receiver to handle opening up the appropriate activity for notifications.

```xml
<application>
  <receiver
    android:name="com.parse.ParsePushBroadcastReceiver"
    android:exported="false">
    <intent-filter>
        <action android:name="com.parse.push.intent.RECEIVE" />
        <action android:name="com.parse.push.intent.DELETE" />
        <action android:name="com.parse.push.intent.OPEN" />
    </intent-filter>
  </receiver>
</application>
```

You can also create your own custom broadcast receiver too.  If you use Parse's default [ParsePushBroadcastReceiver](https://github.com/parse-community/Parse-SDK-Android/blob/master/parse/src/main/java/com/parse/ParsePushBroadcastReceiver.java), using either `alert` or `title` as a key/value pair will trigger a notification message. See [this section](https://docs.parseplatform.org/android/guide/#receiving-pushes) of the Parse documentation.

### Receiving Pushes on Android

If you wish to listen to any pushes sent to a specific channel, you can subscribe by doing the following in your `Application` subclass (registered with `android:name` on the manifest's `<application>` element). The Parse push guide's troubleshooting section says `Parse.initialize()` "must be in your `Application.onCreate`", so subscribe after that call:

```java
public class ParseApplication extends Application {
  public static final String CHANNEL_NAME = "abcd";

  @Override
  public void onCreate() {
    super.onCreate();
    // Parse.initialize(...) goes here
    ParsePush.subscribeInBackground(CHANNEL_NAME);
  }
}
```

After following the steps outlined above, be sure to check out the following resources for more information:

 * [ParsePlatform Push Docs](https://docs.parseplatform.org/android/guide/#push-notifications)
 * [Parse Server Guide](https://docs.parseplatform.org/parse-server/guide/) (see "Push Notifications Quick Start")
 * [CodePath Parse Push Example](https://github.com/codepath/ParsePushNotificationExample) 

Refer to these resources for more information on Parse Server push. 

### Custom Receivers

There are other options for creating custom receivers as well:

* You can also create your own custom receiver as shown in [this example](https://github.com/codepath/ParsePushNotificationExample/blob/master/app/src/main/java/com/test/MyCustomReceiver.java).

* You can programmatically register for broadcast notifications by creating an intent filter and registering the receiver: 

```java
public class MapDemoActivity extends AppCompatActivity {

    MarkerUpdatesReceiver markerUpdatesReceiver;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
     super.onCreate(savedInstanceState);
     markerUpdatesReceiver = new MarkerUpdatesReceiver(this);
     IntentFilter intentFilter = new IntentFilter("com.parse.push.intent.RECEIVE");
     // Parse sends this broadcast with setPackage() scoped to your own app, so the receiver
     // doesn't need to be exported. Apps whose targetSdkVersion is 34 or higher must pass an
     // export flag when registering a receiver at runtime on Android 14 (API 34) or higher;
     // ContextCompat.registerReceiver also works on older devices.
     ContextCompat.registerReceiver(this, markerUpdatesReceiver, intentFilter,
             ContextCompat.RECEIVER_NOT_EXPORTED);
    }

    @Override
    protected void onDestroy() {
      super.onDestroy();
      // avoid memory leaks
      if (markerUpdatesReceiver != null) {
        unregisterReceiver(markerUpdatesReceiver);
      }
    }
    
}
```

NOTE: Parse's Android SDK requires at least one receiver to be declared on startup in your `AndroidManifest.xml` file in order for push messages to be received.

### Testing Push from the Client Side

Let's setup a quick way to validate push is setup correctly.  First, we need to have this echo reply Parse Cloud function defined.  

```javascript
// Defined in cloud/main.js on Parse server side
Parse.Cloud.define('pingReply', async (request) => {
  const customData = request.params.customData;

  if (!customData) {
    throw 'Missing customData!';
  }

  const sender = JSON.parse(customData).sender;
  const query = new Parse.Query(Parse.Installation);
  query.equalTo('installationId', sender);

  try {
    await Parse.Push.send({
      where: query,
      // Parse.Push requires a dictionary, not a string.
      data: { alert: 'The Giants scored!' },
    }, { useMasterKey: true });
    console.log('#### PUSH OK');
  } catch (error) {
    console.log('#### PUSH ERROR' + error.message);
    throw error;
  }

  return 'success';
});
```

Since Parse Server 3.0, cloud functions no longer receive a `response` object (`response.success` / `response.error` were removed): return a value to succeed or throw to fail. Cloud Code also runs on Parse JS SDK 2.0 or later, which removed Backbone-style `success` / `error` callback options in favor of promises, so `Parse.Push.send` is awaited above.

On the client side, we need to execute this Parse Cloud function:

```java
JSONObject payload = new JSONObject();

try {
  payload.put("sender", ParseInstallation.getCurrentInstallation().getInstallationId());
} catch (JSONException e) {
  e.printStackTrace();
}

HashMap<String, String> data = new HashMap<>();
data.put("customData", payload.toString());

ParseCloud.callFunctionInBackground("pingReply", data);
```


### Security Model

The security model chosen for the open source version of Parse is to require any type of push functionality to be implemented as Parse Cloud code executed only on the server side.  Unlike Parse's hosted service, **you cannot implement this type of code** on the actual client:

```java
// Note: This does NOT work with Parse Server at this time
ParsePush push = new ParsePush();
push.setChannel("mychannel");
push.setMessage("this is my message");
push.sendInBackground();
```

You will likely see this error in the API response:

```json
{
    "code": 115,
    "error": "Master key is invalid, you should only use master key to send push"
}
```

Instead, you need to write your own server-side Parse code and have the client invoke it. 

### Troubleshooting 

#### Client Issues

* Make sure to enable logging by using `Parse.setLogLevel(Parse.LOG_LEVEL_DEBUG);` to track down permission issues.  

* Double-check your `<uses-permission>` elements are outside the `<application>` tag (they belong directly inside `<manifest>`).
* Verify that you added `ParseFirebaseMessagingService` to your AndroidManifest.xml file.
* If you are using Facebook's [[Stetho library|Debugging-with-Stetho]] with your Android client, you can see the LogCat statements and verify that FCM tokens (labeled as GCM push tokens) are being registered by API calls to the `/parse/classes/_Installation` endpoint:

```
: Url : http://192.168.3.116:1337/parse/classes/_Installation
```

You should be able to see the `deviceToken`, `installationId`, and `appName` registered:

```
03-02 03:17:27.859 9362-9596/com.test I/ParseLogInterceptor:
Body : {
   "pushType": "gcm",
   "localeIdentifier": "en-US",
   "deviceToken": XXX,
   "appVersion": "1.0",
   "deviceType": "android",
   "appIdentifier": "com.test",
   "installationId": "XXXX",
   "parseVersion": "1.13.1",
   "appName": "PushNotificationDemo",
   "timeZone": "America\/New_York"
}
```

You might also see an abbreviated version similar to the following if the FCM token is registered later:

```
11-06 06:32:20.349 25417-25599/com.example.mapdemo I/ParseLogInterceptor: Body : {
  "pushType": "gcm",
  "deviceToken": "YOUR-TOKEN_HERE",
  "objectId": "Q1Y0GKgktO"
}
11-06 06:32:20.349 25417-25599/com.example.mapdemo I/ParseLogInterceptor: --------------
```

* If FCM is fully setup, your app if properly configured should register itself with your Parse server.  Check your `_Installation` table to verify that the entries were being saved. Clear your app cache or uninstall the app if an entry in the  `_Installation` table hasn't been added.

* Verify that you have all the permissions for FCM setup in your `AndroidManifest.xml` file and that you have the correct receivers configured.

#### Server Issues

* Make sure you are on latest open source Parse version: [![npm version](https://img.shields.io/npm/v/parse-server.svg?style=flat)](https://www.npmjs.com/package/parse-server)  You will want to verify which version the `parse-server` entry in the `dependencies` block of your `package.json` file is set to (see the [example server's package.json](https://github.com/parse-community/parse-server-example/blob/master/package.json)).  Make sure to update this file and redeploy.

* Add `VERBOSE=1` to your server's environment variables — the push adapter writes detailed send/error information into the Parse Server logs.

* You can use this curl command with your application key and master key to send a push to all Android devices:

```bash
 curl -X POST -H "X-Parse-Application-Id: myAppId" -H "X-Parse-Master-Key: myMasterKey" \
-H "Content-Type: application/json" \
-d '{"where": {"deviceType": "android"}, "data": {"action": "com.example.UPDATE_STATUS", "newsItem": "Man bites dog", "name": "Vaughn", "alert": "Ricky Vaughn was injured during the game last night!"}}' \
https://YOUR.PARSE-SERVER.HERE/parse/push
```

Replace `YOUR.PARSE-SERVER.HERE` with your own Parse Server host, the same placeholder the [Parse REST push guide](https://docs.parseplatform.org/rest/guide/) uses.

* Use `heroku logs --app <app_name>` to see what is happening on the server side:

```bash
2016-03-03T09:26:50.032609+00:00 app[web.1]: #### PUSH OK
```

If you see `Can not find sender for push type android`, it means the push configuration is missing its `android` entry — verify the `firebaseServiceAccount` credentials are wired into the `push` config passed to the Parse server.



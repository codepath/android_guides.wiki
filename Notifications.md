## Overview

A notification is a message you can display to the user outside of your application's normal UI. Notifications appear in the phone's notification area and then can be expanded to see more information.

This is typically used to keep the user informed about events that are coming in that they should be aware of such as new email messages, new chat messages or an upcoming calendar event.

Notifications can include actions that let the user take a relevant action from within the notification drawer. At the minimum, all notifications consist of a base layout including:

 * Icon of the app or relevant user image 
 * Title and message
 * Timestamp

Starting with API level 26 (Oreo), notification channels were introduced to give more control over the notifications for users. Notification channels can be enabled/disabled by the user in the Settings app or upon long clicking the notification. Notifications are sorted based on the importance level of the channels. The developers targeting API level 26 and above need to set a channel to a notification at the minimum.

Starting with API level 33 (Android 13), apps must also declare and request the `POST_NOTIFICATIONS` runtime permission before they can post non-exempt notifications. See [Notification runtime permission](#notification-runtime-permission-android-13) below.

For a more detailed look at the design of notifications check out the [Notifications Design](http://developer.android.com/design/patterns/notifications.html) guide.

## Usage

Creating notifications is fairly straightforward. First you construct the notification using the [NotificationCompat.Builder](https://developer.android.com/reference/androidx/core/app/NotificationCompat.Builder) and then you add the notification to the [NotificationManager](https://developer.android.com/reference/android/app/NotificationManager).

Beginning with API Level 26, **a notification must belong to a channel** as shown below. 

### Creating a Notification Channel

For **API level 26 and above**, we need to create a [notification channel](https://developer.android.com/reference/android/app/NotificationChannel.html), provide a unique string id, name, and [importance](https://developer.android.com/reference/android/app/NotificationChannel.html#setImportance(int)) level. Setting the description helps the user to identify the channel. Create the notification channel in the app's [application](https://guides.codepath.org/android/Understanding-the-Android-Application-Class) class. Creating a notification channel again with same id updates the name and description with the new values.

```java
// NotificationChannel only exists on API 26+, so guard the call
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    // Configure the channel
    int importance = NotificationManager.IMPORTANCE_DEFAULT;
    NotificationChannel channel = new NotificationChannel("myChannelId", "My Channel", importance);
    channel.setDescription("Reminders");
    // Register the channel with the notifications manager
    NotificationManager mNotificationManager =
                    (NotificationManager) context.getSystemService(Context.NOTIFICATION_SERVICE);
    mNotificationManager.createNotificationChannel(channel);
}
```

An app can create multiple channels with different ids. Also, one can delete existing channels, however, be aware that they are visible in the settings app. 

### Notification runtime permission (Android 13)

Starting with API level 33, the system also requires the `POST_NOTIFICATIONS` runtime permission before an app can post non-exempt notifications. Add the following to your manifest:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

For apps that target API level 33 or higher, you must additionally request the permission at runtime — for example using `ActivityResultContracts.RequestPermission` — and call `NotificationManagerCompat.areNotificationsEnabled()` to confirm posting is allowed before calling `notify()`. If your app targets API level 32 or lower, on Android 13+ the system shows the permission dialog the first time your app starts an activity after creating a notification channel, or when it starts an activity and then creates its first channel. This is usually at app startup. See the official [Notification runtime permission](https://developer.android.com/develop/ui/views/notifications/notification-permission) guide for details.

### Creating a Notification

Let's build a basic notification using the [NotificationCompat.Builder](https://developer.android.com/reference/androidx/core/app/NotificationCompat.Builder). Typically this will contain at least an icon, a title, body. 

The `NotificationCompat.Builder` constructor takes a channel ID. The ID is required on API level 26 and above and ignored by earlier versions, so the same code works on every API level:

```java
NotificationCompat.Builder mBuilder =
        // The channel ID is used on API 26+ and ignored on older versions
        new NotificationCompat.Builder(this, "myChannelId")
        .setSmallIcon(R.drawable.notification_icon)
        .setContentTitle("My notification")
        .setContentText("Hello World!");
```

The older single-argument `NotificationCompat.Builder(Context)` constructor is deprecated because all posted notifications must specify a channel ID. Don't use it in new code.

Then we just have to append the notification using the [NotificationManager](https://developer.android.com/reference/android/app/NotificationManager):

```java
NotificationManager mNotificationManager =
    (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
// mId allows you to update the notification later on.
mNotificationManager.notify(mId, mBuilder.build());
```

A generic method for creating a simple notification might be:

```java
//  createNotification(56, R.drawable.ic_launcher, "New Message", 
//      "There is a new message from Bob!");
private void createNotification(int nId, int iconRes, String title, String body, String channelId) {
	NotificationCompat.Builder mBuilder = new NotificationCompat.Builder(
			this, channelId).setSmallIcon(iconRes)
			.setContentTitle(title)
			.setContentText(body);

	NotificationManager mNotificationManager = 
            (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
	// mId allows you to update the notification later on.
	mNotificationManager.notify(nId, mBuilder.build());
}
```

### Adding an Action

Notifications can also have actions attached that the user can perform by clicking. Although having an action attached to the notification is optional, you should almost always have at least one action attached.

In order for the notification service to launch an intent in the original application without necessarily starting it up, the notification service will need to use the same permissions required by this application.  A [pending intent](http://stackoverflow.com/questions/2808796/what-is-an-android-pendingintent) is created, which wraps an intent with a token that grants these permissions to the notifications service.  For more information about pending intents, see the [official Android documentation](https://developer.android.com/reference/android/app/PendingIntent).

```java
// First let's define the intent to trigger when notification is selected
// Start out by creating a normal intent (in this case to open an activity)
Intent intent = new Intent(this, SomeActivity.class);
// Next, let's turn this into a PendingIntent using
//   public static PendingIntent getActivity(Context context, int requestCode, 
//       Intent intent, int flags)
int requestID = (int) System.currentTimeMillis(); //unique requestID to differentiate between various notification with same NotifId
// Cancel any old intent and create a new one. Apps targeting Android 12 (API 31)
// or higher must also specify FLAG_IMMUTABLE or FLAG_MUTABLE.
int flags = PendingIntent.FLAG_CANCEL_CURRENT | PendingIntent.FLAG_IMMUTABLE;
PendingIntent pIntent = PendingIntent.getActivity(this, requestID, intent, flags);
// Now we can attach the pendingIntent to a new notification using setContentIntent
Notification noti = new NotificationCompat.Builder(this, "myChannelId")
        .setSmallIcon(R.drawable.notification_icon)
        .setContentTitle("My notification")
        .setContentText("Hello World!")
        .setContentIntent(pIntent)
        .setAutoCancel(true) // Hides the notification after its been selected
        .build();
// Get the notification manager system service
NotificationManager mNotificationManager = 
    (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
// mId allows you to update the notification later on.
mNotificationManager.notify(0, noti);
```

You can also add up to three additional action buttons as well:

```java
// Setup your pending intents first and 
// then call addAction(int icon, CharSequence title, PendingIntent intent)
Notification noti = new NotificationCompat.Builder(this, "myChannelId")
    .....
    .setContentIntent(pIntent)
    .addAction(R.drawable.icon, "Share", sIntent)
    .addAction(R.drawable.icon, "Ignore", iIntent).build();
```

### Adding Direct Reply Support

Android N (API 24) now supports the ability to respond directly to a notification.    The UI contains action icons below the notification.  In the example below, there are 3 different actions to take:

<img src="https://1.bp.blogspot.com/-l-WaE4Rkd6Q/V1hWYDm2slI/AAAAAAAADIQ/0aV2uhEUGNcsRUTpGUsSk2MVPQnwuLywQCLcB/s400/image01.png"/>

First, let's assume we are setting up the notification without this functionality:
```java
// Use standard notification manager builder class
NotificationCompat.Builder builder = new NotificationCompat.Builder(this, "myChannelId")
                .setSmallIcon(R.drawable.ic_launcher)
                .setContentTitle("Image Download Complete!");
```

To leverage the direct reply, you need to setup a `BroadcastReceiver` to receive it. The [official Direct Reply guide](https://developer.android.com/develop/ui/views/notifications/build-notification#reply-action) targets a `BroadcastReceiver` rather than a service: the reply handler runs briefly in the background without resuming the app, and `IntentService` was deprecated in API 30 in favor of `WorkManager` / receivers for short work. Create a `DirectReplyReceiver` and declare it in your `AndroidManifest.xml`:

```java
public class DirectReplyReceiver extends BroadcastReceiver {

    public static final String KEY_TEXT_REPLY = "key_text_reply";
    public static final String KEY_NOTIFY_ID = "key_notify_id";

    @Override
    public void onReceive(Context context, Intent intent) {
      // handle the direct reply here
    }
}
```

Make sure to include this new broadcast receiver in your `AndroidManifest.xml`:

```xml
<application>
  <receiver android:name=".receivers.DirectReplyReceiver"/>
</application>
```

Next, we will create a pending intent to fire this receiver assuming that API version 24 or higher is used. On API 31+ the `PendingIntent` must be marked `FLAG_MUTABLE` so the system can attach the typed reply to the intent's `RemoteInput` results:

```java
if (android.os.Build.VERSION.SDK_INT >= 24) {

  // Setup a DirectReply BroadcastReceiver
  Intent directReplyIntent = new Intent(this, DirectReplyReceiver.class);

  // pass the same notification ID that is later given to notify()
  directReplyIntent.putExtra(DirectReplyReceiver.KEY_NOTIFY_ID, NOTIF_ID);

  // FLAG_MUTABLE is required on API 31+ so the system can attach the typed reply
  int flags = PendingIntent.FLAG_MUTABLE;

  PendingIntent directReplyPendingIntent = PendingIntent.getBroadcast(this, 0, directReplyIntent, flags);
```

We need to set the placeholder text and the key name that will be used to store the text by creating a `RemoteInput` class:

```java
  // Set the placeholder text when the user clicks on the Reply button
  // RemoteInput originally came from Android Wear
  // Reuse the key already declared on DirectReplyReceiver
  RemoteInput remoteInput = new RemoteInput.Builder(DirectReplyReceiver.KEY_TEXT_REPLY)
                    .setLabel("Type Message").build();
```

We need to use this `RemoteInput` class and create a **notification action**.  This notification action will then be passed to the **notification builder** class.

```java
    // Generate the notification action
    NotificationCompat.Action action = new NotificationCompat.Action.Builder(
                    R.drawable.ic_launcher, "Reply", directReplyPendingIntent)
                    .addRemoteInput(remoteInput).build();
    builder.addAction(action);
  } // end of minimum API version 24 check
```

Finally, we should create the notification.  Note that we need to reference the notification ID so that it can be used to acknowledge it in the reply.  Earlier, we passed this notification ID as part of the pending intent.

```java
// Create the notification outside the minimum API 24 version check
Notification noti = builder.build();
NotificationManagerCompat notificationManager = NotificationManagerCompat.from(this);

// NOTIF_ID allows you to update the notification later on.
notificationManager.notify(NOTIF_ID, noti);
```

Finally, we need to setup the `DirectReplyReceiver` to receive this message:

```java
public class DirectReplyReceiver extends BroadcastReceiver {

  // Previous declarations here

  // ...continued 
  @Override
  public void onReceive(Context context, Intent intent) {
    CharSequence directReply = getMessageText(intent);
    if (directReply != null) {
       Notification repliedNotification =
         new NotificationCompat.Builder(context, "myChannelId")
                            .setSmallIcon(R.drawable.ic_launcher)
                            .setContentText("Received: " + directReply)
                            .build();

      NotificationManagerCompat notificationManager = NotificationManagerCompat.from(context);

      int notifyId = intent.getIntExtra(KEY_NOTIFY_ID, -1);
      notificationManager.notify(notifyId, repliedNotification);
    }  
  }

  private CharSequence getMessageText(Intent intent) {
    // Decode the reply text
    Bundle remoteInput = RemoteInput.getResultsFromIntent(intent);
    if (remoteInput != null) {
      return remoteInput.getCharSequence(KEY_TEXT_REPLY);
    }
    return null;
  }
}
```

The final result:

<img src="https://imgur.com/c3an6Cv.png">

The approach can also be used for receiving text in an activity.  The only difference is that you need to use 
`PendingIntent.getActivity()` instead of `PendingIntent.getBroadcast()`, and receiving data needs to use
`getIntent()` in the activity instead of the `onReceive()` callback.

### Adding an Expanded View

Android 4.1 supports expandable notifications. You can also setup the notification to have an expanded view when pressed which gives additional details. See more about that on the [official guide](https://developer.android.com/develop/ui/views/notifications/expanded).

`NotificationCompat` provides several style templates for the expanded view, including `BigPictureStyle` (a large image), `BigTextStyle` (a large block of text), `InboxStyle` (several short summary lines), and `MessagingStyle` (a conversation). Media playback controls use `MediaStyleNotificationHelper.MediaStyle` from AndroidX Media3. The following code demonstrates the usage of `BigTextStyle`:

```java
Notification noti = new NotificationCompat.Builder(this, "myChannelId")
.....
.setStyle(new NotificationCompat.BigTextStyle().bigText(longText)) 
```

### Canceling Notifications

The user can dismiss all notification or if you set your notification to auto-cancel it is also removed once the user selects it.
You can also call the cancel() for a specific notification ID on the NotificationManager.

```java
// Store some notification id as `nId`
NotificationManager mNotificationManager = 
  (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
mNotificationManager.cancel(nId);
```

See  the [official notifications guide](https://developer.android.com/guide/topics/ui/notifiers/notifications.html) for more details.

### Adding a Large Icon

If the notification should display a larger, higher-quality image, we can use the `setLargeIcon` method to set a large (64x64) image as the icon. A common usage of this is to show a picture of the person's face that is associated with the notification:

<img src="https://i.imgur.com/iuPmvzA.png" />

This can be done with the following code:

```java
// .setLargeIcon expects a bitmap
Bitmap largeIcon = BitmapFactory.decodeResource(getResources(), 
    R.drawable.my_large_icon);
// Pass in the bitmap as the large icon
NotificationCompat.Builder mBuilder = new NotificationCompat.Builder(this, "myChannelId")
    ...
    .setLargeIcon(largeIcon);
```

In the current notification template, shown in the "Notification anatomy" figure of the official [About notifications](https://developer.android.com/develop/ui/compose/notifications) guide, the large icon appears on the right side of the notification, and the small icon stays in the header next to the app name. That guide recommends using the large icon only for things like contact photos, not for your app icon.

## References

 * <https://developer.android.com/guide/topics/ui/notifiers/notifications.html>
 * <http://developer.android.com/design/patterns/notifications.html>
 * <https://www.vogella.com/articles/AndroidNotifications/article.html>
 * <http://www.javacodegeeks.com/2013/08/android-notification-with-sound-and-icon-tutorial.html>
 * <http://developer.android.com/reference/android/app/Notification.html>
 * <https://developer.android.com/reference/androidx/core/app/NotificationCompat.Builder>
 * <https://android-developers.googleblog.com/2016/06/notifications-in-android-n.html>
 * <https://code.tutsplus.com/tutorials/android-o-how-to-use-notification-channels--cms-28616>

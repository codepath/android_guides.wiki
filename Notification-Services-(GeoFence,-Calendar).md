## Overview

A common pattern is to notify the user when something happens while your app is not on screen. Examples include a reminder shortly before a scheduled (calendar-style) event, or an alert when the user arrives at or leaves a place.

You don't need a long-running background `Service` for this. Instead, you register a [`PendingIntent`](https://developer.android.com/reference/android/app/PendingIntent) with a system service. The system fires it later, even when your app isn't running, and a [`BroadcastReceiver`](https://developer.android.com/reference/android/content/BroadcastReceiver) in your app responds by posting a [[notification|Notifications]]. This guide covers two triggers:

* **Timed events**: [`AlarmManager`](https://developer.android.com/develop/background-work/services/alarms) fires the receiver at a chosen time. The official alarms guide describes alarms as a way to "schedule operations without relying on timers or continuously running services".
* **Geofences**: the Google Play services [Geofencing API](https://developer.android.com/develop/sensors-and-location/location/geofencing) fires the receiver when the device enters or exits a circular area around a location.

Both triggers post through the same notification helper, shown first.

## Usage

### Creating the Notification

Notifications on Android 8.0 (API level 26) and higher must belong to a channel. On Android 13 (API level 33) and higher, posting also requires the `POST_NOTIFICATIONS` runtime permission. Declare it in `AndroidManifest.xml` and request it from an activity, as described in [[Notification runtime permission|Notifications#notification-runtime-permission-android-13]]:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

The helpers below follow the official [Create a notification](https://developer.android.com/develop/ui/views/notifications/build-notification) guide. Call `createReminderChannel()` once at startup, for example from your [[Application class|Understanding-the-Android-Application-Class]]'s `onCreate()`. Creating a channel that already exists does nothing, so this is safe to repeat.

```kotlin
const val REMINDER_CHANNEL_ID = "reminders"

fun createReminderChannel(context: Context) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        val channel = NotificationChannel(
            REMINDER_CHANNEL_ID,
            "Reminders",
            NotificationManager.IMPORTANCE_DEFAULT
        ).apply {
            description = "Timed and location-based reminders"
        }
        context.getSystemService(NotificationManager::class.java)
            ?.createNotificationChannel(channel)
    }
}

fun showReminderNotification(context: Context, notificationId: Int, title: String, text: String) {
    // On API 33+ this checks the POST_NOTIFICATIONS runtime permission. On older
    // versions, ContextCompat instead reports whether notifications are enabled.
    if (ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS)
        != PackageManager.PERMISSION_GRANTED
    ) {
        return
    }

    // Open the app when the user taps the notification.
    val contentIntent = PendingIntent.getActivity(
        context,
        0,
        Intent(context, MainActivity::class.java),
        PendingIntent.FLAG_IMMUTABLE
    )

    val notification = NotificationCompat.Builder(context, REMINDER_CHANNEL_ID)
        .setSmallIcon(R.drawable.ic_notification)
        .setContentTitle(title)
        .setContentText(text)
        .setPriority(NotificationCompat.PRIORITY_DEFAULT)
        .setContentIntent(contentIntent)
        .setAutoCancel(true)
        .build()

    NotificationManagerCompat.from(context).notify(notificationId, notification)
}
```

On Android versions below 13, `ContextCompat.checkSelfPermission()` handles `POST_NOTIFICATIONS` specially. Instead of checking a permission those versions don't have, it returns the result of [`NotificationManagerCompat.areNotificationsEnabled()`](https://developer.android.com/reference/androidx/core/app/NotificationManagerCompat#areNotificationsEnabled()). That makes the same check safe on every API level.

### Scheduling a Notification on a Timed Event

To show a reminder at a specific time, schedule an alarm whose `PendingIntent` targets a receiver. When the receiver runs, it posts the notification. First, define the receiver:

```kotlin
class ReminderReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val title = intent.getStringExtra(EXTRA_TITLE) ?: return
        val reminderId = intent.getIntExtra(EXTRA_ID, 0)
        showReminderNotification(context, reminderId, title, "Starting soon")
    }

    companion object {
        const val EXTRA_ID = "reminder_id"
        const val EXTRA_TITLE = "reminder_title"
    }
}
```

Register it inside the `<application>` element of the manifest:

```xml
<receiver android:name=".ReminderReceiver" />
```

Then schedule the alarm. If you set a second alarm with an equivalent `PendingIntent`, it replaces the first one. Give each reminder its own request code so that reminders don't overwrite each other:

```kotlin
fun scheduleReminder(context: Context, reminderId: Int, title: String, triggerAtMillis: Long) {
    val intent = Intent(context, ReminderReceiver::class.java)
        .putExtra(ReminderReceiver.EXTRA_ID, reminderId)
        .putExtra(ReminderReceiver.EXTRA_TITLE, title)
    val pendingIntent = PendingIntent.getBroadcast(
        context,
        reminderId, // a distinct request code per reminder
        intent,
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )
    val alarmManager = context.getSystemService(AlarmManager::class.java) ?: return

    // Inexact alarm: never fires before triggerAtMillis, and can fire during Doze.
    alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, triggerAtMillis, pendingIntent)
}

// Example: remind the user 15 minutes before a meeting at 9:00 a.m. on December 1, 2026.
val meetingStart = Calendar.getInstance().apply {
    set(2026, Calendar.DECEMBER, 1, 9, 0, 0)
}
scheduleReminder(
    context,
    reminderId = 42,
    title = "Team stand-up",
    triggerAtMillis = meetingStart.timeInMillis - 15 * 60 * 1000
)
```

`setAndAllowWhileIdle()` sets an *inexact* alarm. According to the [alarms guide](https://developer.android.com/develop/background-work/services/alarms), an inexact alarm never goes off before the trigger time. On Android 12 (API level 31) and higher, the system delivers it within one hour of the trigger time unless battery-saving restrictions such as Doze or battery saver are in effect. The guide recommends inexact alarms for most apps. Keep these points in mind:

* **Exact alarms are for apps whose core feature depends on precise timing**, such as an alarm clock or a calendar app. For apps that target Android 12 or higher, exact alarms require the "Alarms & reminders" special app access. Declare [`SCHEDULE_EXACT_ALARM`](https://developer.android.com/reference/android/Manifest.permission#SCHEDULE_EXACT_ALARM) in the manifest. Apps that target Android 13 or higher may instead declare `USE_EXACT_ALARM`, which is limited to specific use cases and subject to Google Play policy. `SCHEDULE_EXACT_ALARM` is not pre-granted to fresh installs of apps that target Android 13 or higher, and the user can revoke it. Before setting an exact alarm, check [`canScheduleExactAlarms()`](https://developer.android.com/reference/android/app/AlarmManager#canScheduleExactAlarms()) and fall back to an inexact alarm:

  ```kotlin
  if (Build.VERSION.SDK_INT < Build.VERSION_CODES.S || alarmManager.canScheduleExactAlarms()) {
      alarmManager.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, triggerAtMillis, pendingIntent)
  } else {
      alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, triggerAtMillis, pendingIntent)
  }
  ```

* **Alarms don't survive a reboot.** The system cancels all alarms when the device shuts down. Store your reminders persistently, then reschedule them from a receiver for the `BOOT_COMPLETED` broadcast. This requires the `RECEIVE_BOOT_COMPLETED` permission. See "Start an alarm when the device restarts" in the [alarms guide](https://developer.android.com/develop/background-work/services/alarms).
* **To cancel a reminder**, rebuild the same `PendingIntent` (same request code and an equivalent intent) and pass it to `AlarmManager.cancel()`.
* **For deferrable work that isn't tied to a precise time**, such as syncing data and then notifying the user, use [[WorkManager|Repeating-Periodic-Tasks#workmanager]] instead of an alarm.

### Adding a GeoFence

A geofence is a circle defined by a latitude, a longitude, and a radius. Location Services can notify your app when the device enters or exits the circle, or after it stays inside (*dwells*) for a set duration. All snippets in this section follow the official [Create and monitor geofences](https://developer.android.com/develop/sensors-and-location/location/geofencing) guide.

Add the Google Play services location library to `app/build.gradle`. To find the newest release, see the [Google Play services setup guide](https://developers.google.com/android/guides/setup).

```gradle
dependencies {
    implementation 'com.google.android.gms:play-services-location:21.4.0'
}
```

Declare the location permissions and the receiver that will handle geofence transitions in the manifest:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<!-- Required for geofencing when the app targets Android 10 (API level 29) or higher -->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />

<application ...>
    <receiver android:name=".GeofenceBroadcastReceiver" />
</application>
```

Geofencing requires `ACCESS_FINE_LOCATION`. Apps that target Android 10 (API level 29) or higher also need `ACCESS_BACKGROUND_LOCATION`. On Android 11 (API level 30) and higher, the permission dialog no longer offers an **Allow all the time** option. The user has to enable background location on the app's settings page instead. A typical flow is to request foreground location first. Later, explain why the feature needs background access and send the user to settings. See [Request background location](https://developer.android.com/develop/sensors-and-location/location/permissions/background) and [[Runtime Permissions|Understanding-App-Permissions#runtime-permissions]].

Next, create the geofences and register them with a `PendingIntent` that targets the receiver:

```kotlin
class GeofenceHelper(private val context: Context) {

    private val geofencingClient = LocationServices.getGeofencingClient(context)

    // Reuse the same PendingIntent for addGeofences() and removeGeofences().
    private val geofencePendingIntent: PendingIntent by lazy {
        val intent = Intent(context, GeofenceBroadcastReceiver::class.java)
        var flags = PendingIntent.FLAG_UPDATE_CURRENT
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            // Starting with Android 12 (API level 31), this PendingIntent must be mutable.
            flags = flags or PendingIntent.FLAG_MUTABLE
        }
        PendingIntent.getBroadcast(context, 0, intent, flags)
    }

    // Call this only after the user grants fine and (on API 29+) background location.
    @SuppressLint("MissingPermission")
    fun addGeofence(requestId: String, latitude: Double, longitude: Double) {
        val geofence = Geofence.Builder()
            .setRequestId(requestId)
            // Google recommends a radius of at least 100-150 meters.
            .setCircularRegion(latitude, longitude, 150f)
            .setExpirationDuration(Geofence.NEVER_EXPIRE)
            .setTransitionTypes(
                Geofence.GEOFENCE_TRANSITION_ENTER or Geofence.GEOFENCE_TRANSITION_EXIT
            )
            .build()

        val request = GeofencingRequest.Builder()
            // Also trigger ENTER if the device is already inside the geofence.
            .setInitialTrigger(GeofencingRequest.INITIAL_TRIGGER_ENTER)
            .addGeofence(geofence)
            .build()

        geofencingClient.addGeofences(request, geofencePendingIntent)
            .addOnSuccessListener { Log.d(TAG, "Added geofence $requestId") }
            .addOnFailureListener { e -> Log.e(TAG, "Could not add geofence $requestId", e) }
    }

    fun removeAllGeofences() {
        geofencingClient.removeGeofences(geofencePendingIntent)
    }

    companion object {
        private const val TAG = "GeofenceHelper"
    }
}
```

If the user drives past a geofence often, entering and exiting can spam them with alerts. To reduce this, use `GEOFENCE_TRANSITION_DWELL` with [`setLoiteringDelay()`](https://developers.google.com/android/reference/com/google/android/gms/location/Geofence.Builder#setLoiteringDelay(int)) so that the alert only fires after the user stays inside the area for a while.

### GeoFence Notifications

When a transition happens, Location Services sends the `PendingIntent`. The receiver reads the event with [`GeofencingEvent.fromIntent()`](https://developers.google.com/android/reference/com/google/android/gms/location/GeofencingEvent#fromIntent(android.content.Intent)) and posts a notification. Per its reference documentation, `fromIntent()` returns `null` if the intent is null or doesn't contain a geofencing event. `getTriggeringGeofences()` can also return `null`. Handle both cases:

```kotlin
class GeofenceBroadcastReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val event = GeofencingEvent.fromIntent(intent) ?: return
        if (event.hasError()) {
            Log.e(TAG, GeofenceStatusCodes.getStatusCodeString(event.errorCode))
            return
        }

        val action = when (event.geofenceTransition) {
            Geofence.GEOFENCE_TRANSITION_ENTER -> "Arrived at"
            Geofence.GEOFENCE_TRANSITION_EXIT -> "Left"
            else -> return
        }

        // A single event can trigger several geofences.
        event.triggeringGeofences?.forEach { geofence ->
            showReminderNotification(
                context,
                geofence.requestId.hashCode(),
                "$action ${geofence.requestId}",
                "Tap to open the app"
            )
        }
    }

    companion object {
        private const val TAG = "GeofenceReceiver"
    }
}
```

The official guide also lists these behaviors and limits:

* **Don't launch an activity from the receiver.** UI should only appear in response to a user action, so post a notification and let the user tap it.
* **Expect latency.** Alerts usually arrive in under 2 minutes. On Android 8.0 (API level 26) and higher, background apps are subject to [background location limits](https://developer.android.com/about/versions/oreo/background-location-limits), and latency averages about 2-3 minutes. After a device has been stationary for a long time, latency can reach up to 6 minutes.
* **Each app can register at most 100 geofences per device user.** If you set an expiration duration, Location Services removes the geofence automatically when it expires.
* **Re-register geofences when needed.** The system restores geofences after Google Play services updates or restarts. Your app must register them again after a reboot, after a reinstall, after the app's or Google Play services' data is cleared, and after a `GEOFENCE_NOT_AVAILABLE` alert.
* **Don't rely on geofencing on Wear OS.** The geofencing APIs aren't power-efficient there, and Google doesn't recommend them on Wear devices.

For a complete, runnable project, see the [geofencing sample](https://github.com/android/platform-samples/tree/main/samples/location/src/main/java/com/example/platform/location/geofencing) in `android/platform-samples`.

## References

 * <https://developer.android.com/develop/sensors-and-location/location/geofencing>
 * <https://developer.android.com/develop/sensors-and-location/location/permissions/background>
 * <https://developer.android.com/develop/background-work/services/alarms>
 * <https://developer.android.com/develop/ui/views/notifications/build-notification>
 * <https://developers.google.com/android/reference/com/google/android/gms/location/GeofencingEvent>
 * <https://developer.android.com/reference/android/app/Notification>

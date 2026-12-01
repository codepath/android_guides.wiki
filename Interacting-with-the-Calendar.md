## Overview

This guide shows how to work with a user's calendar from an app. There are two approaches:

* **Calendar intents.** Your app hands the work to the device's Calendar app, which shows a pre-filled form. The user confirms, edits or cancels, then returns to your app. Your app needs **no calendar permissions** for this. The [official Calendar Provider guide](https://developer.android.com/identity/providers/calendar-provider) calls this "the recommended approach" for apps that aren't full calendar apps or sync adapters.
* **The Calendar Provider (`CalendarContract`).** Your app reads and writes the calendar database directly through a `ContentResolver`. Use this when you need to list calendars or events, or to insert events without user interaction. It requires the `READ_CALENDAR` and/or `WRITE_CALENDAR` permissions.

The snippets below assume they run inside an `Activity`, which supplies `startActivity()` and `getContentResolver()` (`contentResolver` in Kotlin). They use these imports (the Kotlin snippets use the same imports without the semicolons):

```java
import android.content.ActivityNotFoundException;
import android.content.ContentResolver;
import android.content.ContentUris;
import android.content.ContentValues;
import android.content.Intent;
import android.database.Cursor;
import android.net.Uri;
import android.provider.CalendarContract;
import android.provider.CalendarContract.Calendars;
import android.provider.CalendarContract.Events;
import android.provider.CalendarContract.Instances;
import java.util.Calendar;
import java.util.TimeZone;
```

## Using Intents to Manage the Calendar

The Calendar Provider's [Calendar intents section](https://developer.android.com/identity/providers/calendar-provider#intents) lists the supported intents:

| Action | Data URI | Result |
|---|---|---|
| `Intent.ACTION_INSERT` | `Events.CONTENT_URI` | Opens a new-event form pre-filled from the extras |
| `Intent.ACTION_EDIT` | `ContentUris.withAppendedId(Events.CONTENT_URI, eventId)` | Opens an existing event for editing |
| `Intent.ACTION_VIEW` | `ContentUris.withAppendedId(Events.CONTENT_URI, eventId)` | Shows an existing event |
| `Intent.ACTION_VIEW` | `CalendarContract.CONTENT_URI` + `/time/<millis>` | Opens the calendar at a date |

### Adding an event with an intent

`ACTION_INSERT` accepts the extras `CalendarContract.EXTRA_EVENT_BEGIN_TIME` and `EXTRA_EVENT_END_TIME`, both in UTC milliseconds since the epoch. It also accepts `EXTRA_EVENT_ALL_DAY`, `Intent.EXTRA_EMAIL` (a comma-separated list of invitees) and the event columns `Events.TITLE`, `DESCRIPTION`, `EVENT_LOCATION`, `RRULE`, `ACCESS_LEVEL` and `AVAILABILITY`. Wrap `startActivity()` in a `try`/`catch` for `ActivityNotFoundException`. The [sending-intents guide](https://developer.android.com/training/basics/intents/sending) ("Handle the situation where no app can receive an intent") explains that this exception is thrown when no installed app can handle the intent, for example on a device without a calendar app.

```java
Calendar beginTime = Calendar.getInstance();
beginTime.set(2027, Calendar.JANUARY, 19, 7, 30);
Calendar endTime = Calendar.getInstance();
endTime.set(2027, Calendar.JANUARY, 19, 8, 30);

Intent intent = new Intent(Intent.ACTION_INSERT)
        .setData(Events.CONTENT_URI)
        .putExtra(CalendarContract.EXTRA_EVENT_BEGIN_TIME, beginTime.getTimeInMillis())
        .putExtra(CalendarContract.EXTRA_EVENT_END_TIME, endTime.getTimeInMillis())
        .putExtra(Events.TITLE, "Yoga")
        .putExtra(Events.DESCRIPTION, "Group class")
        .putExtra(Events.EVENT_LOCATION, "The gym")
        .putExtra(Events.AVAILABILITY, Events.AVAILABILITY_BUSY)
        .putExtra(Intent.EXTRA_EMAIL, "rowan@example.com,trevor@example.com");

try {
    startActivity(intent);
} catch (ActivityNotFoundException e) {
    // No calendar app is installed; tell the user or hide this feature.
}
```

```kotlin
val beginMillis = Calendar.getInstance().run {
    set(2027, Calendar.JANUARY, 19, 7, 30)
    timeInMillis
}
val endMillis = Calendar.getInstance().run {
    set(2027, Calendar.JANUARY, 19, 8, 30)
    timeInMillis
}

val intent = Intent(Intent.ACTION_INSERT)
    .setData(Events.CONTENT_URI)
    .putExtra(CalendarContract.EXTRA_EVENT_BEGIN_TIME, beginMillis)
    .putExtra(CalendarContract.EXTRA_EVENT_END_TIME, endMillis)
    .putExtra(Events.TITLE, "Yoga")
    .putExtra(Events.DESCRIPTION, "Group class")
    .putExtra(Events.EVENT_LOCATION, "The gym")
    .putExtra(Events.AVAILABILITY, Events.AVAILABILITY_BUSY)
    .putExtra(Intent.EXTRA_EMAIL, "rowan@example.com,trevor@example.com")

try {
    startActivity(intent)
} catch (e: ActivityNotFoundException) {
    // No calendar app is installed; tell the user or hide this feature.
}
```

The Calendar app supplies a default time zone for events inserted this way, so you don't set one yourself.

### Viewing or editing with an intent

To open the calendar at a particular moment, append `time/<millis>` to `CalendarContract.CONTENT_URI`. To show or edit an event, append the event's ID to `Events.CONTENT_URI`. With `ACTION_EDIT`, you can pre-fill changed fields as extras:

```java
// Open the calendar at a date
Uri.Builder builder = CalendarContract.CONTENT_URI.buildUpon();
builder.appendPath("time");
ContentUris.appendId(builder, beginTime.getTimeInMillis());
Intent viewDate = new Intent(Intent.ACTION_VIEW).setData(builder.build());

// Edit an existing event (eventId comes from a provider query or insert)
Uri eventUri = ContentUris.withAppendedId(Events.CONTENT_URI, eventId);
Intent editEvent = new Intent(Intent.ACTION_EDIT)
        .setData(eventUri)
        .putExtra(Events.TITLE, "My New Title");
```

```kotlin
// Open the calendar at a date
val builder = CalendarContract.CONTENT_URI.buildUpon().appendPath("time")
ContentUris.appendId(builder, beginMillis)
val viewDate = Intent(Intent.ACTION_VIEW).setData(builder.build())

// Edit an existing event (eventId comes from a provider query or insert)
val eventUri = ContentUris.withAppendedId(Events.CONTENT_URI, eventId)
val editEvent = Intent(Intent.ACTION_EDIT)
    .setData(eventUri)
    .putExtra(Events.TITLE, "My New Title")
```

Launch these the same way, with `startActivity()` inside a `try`/`catch`.

## Interacting with the Calendar Content Provider

The [Calendar Provider](https://developer.android.com/identity/providers/calendar-provider) stores a user's calendar events. Its API lets you query, insert, update and delete calendars, events, attendees, reminders and more. Each table is a `CalendarContract` class with its own `CONTENT_URI`, for example `Calendars`, `Events`, `Instances`, `Attendees` and `Reminders`.

### Permissions

Reading needs `READ_CALENDAR`. Inserting, updating or deleting needs `WRITE_CALENDAR`. Declare them in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.READ_CALENDAR" />
<uses-permission android:name="android.permission.WRITE_CALENDAR" />
```

Both are declared with `android:protectionLevel="dangerous"` in the [platform manifest](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/res/AndroidManifest.xml). On Android 6.0 (API level 23) and higher, the user must also grant them at runtime. Before any provider call, check `ContextCompat.checkSelfPermission()` and, if needed, request the permission with the `ActivityResultContracts.RequestPermission` launcher described in [Request runtime permissions](https://developer.android.com/training/permissions/requesting). See also [[Understanding App Permissions|Understanding-App-Permissions]].

### Run provider calls off the main thread

The official guide runs its examples on the UI thread "for simplicity". It notes that in practice, queries, inserts and updates should run on a background thread. The snippets below show only the provider calls. Run them from a background executor or coroutine, and post any UI updates back to the main thread.

### Listing the user's calendars

Query `Calendars.CONTENT_URI` with a projection. To keep only the calendars of one account, filter on `Calendars.ACCOUNT_NAME`. You must then also filter on `Calendars.ACCOUNT_TYPE`, because the guide says an account "is only considered unique given both its `ACCOUNT_NAME` and its `ACCOUNT_TYPE`". The example below passes a `null` selection to list every calendar on the device.

```java
private static final String[] CALENDAR_PROJECTION = new String[] {
    Calendars._ID,                    // 0
    Calendars.ACCOUNT_NAME,           // 1
    Calendars.CALENDAR_DISPLAY_NAME,  // 2
    Calendars.OWNER_ACCOUNT           // 3
};
private static final int PROJECTION_ID_INDEX = 0;
private static final int PROJECTION_ACCOUNT_NAME_INDEX = 1;
private static final int PROJECTION_DISPLAY_NAME_INDEX = 2;
private static final int PROJECTION_OWNER_ACCOUNT_INDEX = 3;

void listCalendars() {
    ContentResolver cr = getContentResolver();
    try (Cursor cur = cr.query(Calendars.CONTENT_URI, CALENDAR_PROJECTION,
            null, null, null)) {
        while (cur != null && cur.moveToNext()) {
            long calId = cur.getLong(PROJECTION_ID_INDEX);
            String displayName = cur.getString(PROJECTION_DISPLAY_NAME_INDEX);
            String accountName = cur.getString(PROJECTION_ACCOUNT_NAME_INDEX);
            String ownerName = cur.getString(PROJECTION_OWNER_ACCOUNT_INDEX);
            // Do something with the values, e.g. let the user pick calId
        }
    }
}
```

```kotlin
private val CALENDAR_PROJECTION = arrayOf(
    Calendars._ID,                    // 0
    Calendars.ACCOUNT_NAME,           // 1
    Calendars.CALENDAR_DISPLAY_NAME,  // 2
    Calendars.OWNER_ACCOUNT           // 3
)

fun listCalendars() {
    contentResolver.query(Calendars.CONTENT_URI, CALENDAR_PROJECTION, null, null, null)
        ?.use { cur ->
            while (cur.moveToNext()) {
                val calId: Long = cur.getLong(0)
                val accountName: String? = cur.getString(1)
                val displayName: String? = cur.getString(2)
                val ownerName: String? = cur.getString(3)
                // Do something with the values, e.g. let the user pick calId
            }
        }
}
```

`ContentResolver.query()` can return `null`, so the Java loop checks for it and the Kotlin version uses `?.use`. Both close the cursor when they finish.

### Inserting an event directly

The guide's rules for inserting into `Events.CONTENT_URI`:

* You must include `CALENDAR_ID` and `DTSTART`.
* You must include `EVENT_TIMEZONE`. `TimeZone.getAvailableIDs()` lists valid IDs.
* A non-recurring event needs `DTEND`. A recurring event needs `DURATION` plus `RRULE` or `RDATE`.

The returned URI ends with the new event's ID. You need that ID for later updates, deletes, attendees or reminders.

```java
long insertEvent(long calId, long startMillis, long endMillis) {
    ContentValues values = new ContentValues();
    values.put(Events.CALENDAR_ID, calId);
    values.put(Events.DTSTART, startMillis);
    values.put(Events.DTEND, endMillis);
    values.put(Events.TITLE, "Jazzercise");
    values.put(Events.DESCRIPTION, "Group workout");
    values.put(Events.EVENT_TIMEZONE, TimeZone.getDefault().getID());

    Uri uri = getContentResolver().insert(Events.CONTENT_URI, values);
    if (uri == null) {
        return -1; // Insert failed
    }
    return ContentUris.parseId(uri);
}
```

```kotlin
fun insertEvent(calId: Long, startMillis: Long, endMillis: Long): Long? {
    val values = ContentValues().apply {
        put(Events.CALENDAR_ID, calId)
        put(Events.DTSTART, startMillis)
        put(Events.DTEND, endMillis)
        put(Events.TITLE, "Jazzercise")
        put(Events.DESCRIPTION, "Group workout")
        put(Events.EVENT_TIMEZONE, TimeZone.getDefault().id)
    }
    val uri: Uri? = contentResolver.insert(Events.CONTENT_URI, values)
    return uri?.let { ContentUris.parseId(it) }
}
```

Use the `calId` you got from the calendar query above, not a hard-coded number. Calendar IDs differ from device to device.

To update or delete an event, pass `ContentUris.withAppendedId(Events.CONTENT_URI, eventId)` to `ContentResolver.update()` or `delete()`. The official guide's "Update events" and "Delete events" sections (under "Events table") cover these calls. The same pattern adds attendees and reminders through `Attendees.CONTENT_URI` and `Reminders.CONTENT_URI`.

### Querying events within a time range

Use the read-only `Instances` table to answer "what's on the calendar between A and B?". It has one row per occurrence, so a recurring event appears once for each time it repeats. Put the range in the URI by appending the start and end milliseconds to `Instances.CONTENT_URI`:

```java
private static final String[] INSTANCE_PROJECTION = new String[] {
    Instances.EVENT_ID,  // 0
    Instances.BEGIN,     // 1
    Instances.TITLE      // 2
};

void listEventsBetween(long startMillis, long endMillis) {
    Uri.Builder builder = Instances.CONTENT_URI.buildUpon();
    ContentUris.appendId(builder, startMillis);
    ContentUris.appendId(builder, endMillis);

    try (Cursor cur = getContentResolver().query(builder.build(),
            INSTANCE_PROJECTION, null, null, Instances.BEGIN + " ASC")) {
        while (cur != null && cur.moveToNext()) {
            long eventId = cur.getLong(0);
            long begin = cur.getLong(1);
            String title = cur.getString(2);
            // Do something with the values
        }
    }
}
```

```kotlin
private val INSTANCE_PROJECTION = arrayOf(
    Instances.EVENT_ID,  // 0
    Instances.BEGIN,     // 1
    Instances.TITLE      // 2
)

fun listEventsBetween(startMillis: Long, endMillis: Long) {
    val builder = Instances.CONTENT_URI.buildUpon()
    ContentUris.appendId(builder, startMillis)
    ContentUris.appendId(builder, endMillis)

    contentResolver.query(builder.build(), INSTANCE_PROJECTION, null, null,
        "${Instances.BEGIN} ASC")?.use { cur ->
        while (cur.moveToNext()) {
            val eventId: Long = cur.getLong(0)
            val begin: Long = cur.getLong(1)
            val title: String? = cur.getString(2)
            // Do something with the values
        }
    }
}
```

To limit results to one event's occurrences, pass a selection such as `Instances.EVENT_ID + " = ?"` with the event ID as the selection argument.

## References

* <https://developer.android.com/identity/providers/calendar-provider>
* <https://developer.android.com/reference/android/provider/CalendarContract>
* <https://developer.android.com/training/basics/intents/sending>
* <https://developer.android.com/training/permissions/requesting>
* <https://www.grokkingandroid.com/intents-of-androids-calendar-app/> (2012 article on the Calendar app's intents)

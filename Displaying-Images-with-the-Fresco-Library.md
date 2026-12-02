## Overview
[[Fresco|https://frescolib.org]] is a powerful library for displaying images in Android. Early releases supported devices back to Gingerbread (API 9), but the [v2.3.0 release notes](https://github.com/facebook/fresco/releases/tag/v2.3.0) "Bumped Fresco's minSdk to 14", so current releases require a higher `minSdk`. It downloads and caches remote images in a memory efficient manner, using a special region of non-garbage collected memory on Android called `ashmem`.

## Terms
When working with Fresco, it's helpful to be familiar with the following terms:
* ImagePipeline - Responsible for getting you the image. It fetches from the network, a local file, a content provider, or a local resource. It keeps a cache of compressed images in local storage, and a second cache of decompressed images in memory.
* Drawee - Drawees deal with rendering images on screen and are made up of 3 parts.
  * DraweeView - The view that shows the image. It extends from `ImageView`, but only for convenience (see the [[gotchas|Displaying-Images-with-the-Fresco-Library#gotchas]] below for more info on this). Most of the time you'll be using a `SimpleDraweeView` in your code.
  * DraweeHierarchy - Fresco provides a lot of customization. You can add a placeholderImage, a retryImage, a failureImage, a backgroundImage, etc. The hierarchy is what keeps track of all these drawables and when they should be shown.
  * DraweeController - This is the class responsible for dealing with the image loader. Fresco allows you to customize the image loader if you don't want to use the provided `ImagePipeline`.

## Getting Started

First, make sure to add the Fresco dependency in your app/build.gradle file:
```gradle
dependencies {
    implementation 'com.facebook.fresco:fresco:3.9.0'
}
```
Then, in your `AndroidManifest.xml` make sure you have the Internet permission if you plan to fetch any images from the network:
```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Next, make sure to initialize Fresco. Fresco needs to be initialized before you call `setContentView()` in any `Activity` that uses `Fresco`. The [Fresco getting started guide](https://frescolib.org/docs/index.html) notes that "You should only do this 1 time, so placing the initialization in your Application is a good idea":

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        Fresco.initialize(this);
    }
}
```

Register the class with `android:name=".MyApplication"` on the `<application>` element of your `AndroidManifest.xml` (see the [[Application class guide|Understanding-the-Android-Application-Class]]).

And then include it in your layout:
```xml
<com.facebook.drawee.view.SimpleDraweeView
    android:id="@+id/sdvImage"
    android:layout_width="130dp"
    android:layout_height="130dp"
    fresco:placeholderImage="@drawable/myPlaceholderImage" />
```
**Note:** If you want to use any Fresco defined properties, you'll need to add a custom namespace definition:
`xmlns:fresco="http://schemas.android.com/apk/res-auto"`

Finally, set the actual image URI:
```java
Uri imageUri = Uri.parse("https://i.imgur.com/tGbaZCY.jpg");
SimpleDraweeView draweeView = (SimpleDraweeView) findViewById(R.id.sdvImage);
draweeView.setImageURI(imageUri);
```

## Customization
That's all you need to get started using Fresco, but Fresco can do much more than that. Below you can find a majority of the properties that Fresco supports.

```xml
<com.facebook.drawee.view.SimpleDraweeView
    android:id="@+id/my_image_view"
    android:layout_width="20dp"
    android:layout_height="20dp"
    fresco:fadeDuration="300"
    fresco:actualImageScaleType="focusCrop"
    fresco:placeholderImage="@color/wait_color"
    fresco:placeholderImageScaleType="fitCenter"
    fresco:failureImage="@drawable/error"
    fresco:failureImageScaleType="centerInside"
    fresco:retryImage="@drawable/retrying"
    fresco:retryImageScaleType="centerCrop"
    fresco:progressBarImage="@drawable/progress_bar"
    fresco:progressBarImageScaleType="centerInside"
    fresco:progressBarAutoRotateInterval="1000"
    fresco:backgroundImage="@color/blue"
    fresco:overlayImage="@drawable/watermark"
    fresco:pressedStateOverlayImage="@color/red"
    fresco:roundAsCircle="false"
    fresco:roundedCornerRadius="1dp"
    fresco:roundTopLeft="true"
    fresco:roundTopRight="false"
    fresco:roundBottomLeft="false"
    fresco:roundBottomRight="true"
    fresco:roundWithOverlayColor="@color/corner_color"
    fresco:roundingBorderWidth="2dp"
    fresco:roundingBorderColor="@color/border_color" />
```

**Note:** DraweeView doesn't support specifying `wrap_content` for the `layout_width` or `layout_height` attributes. This is to prevent situations where your placeholder image might be a different size than your actual image, forcing Android to do another layout pass once the actual image comes in.

There is only one case where DraweeView supports `wrap_content` and this is for the helpful `viewAspectRatio` property, allowing you to configure an aspect ratio.

```xml
<com.facebook.drawee.view.SimpleDraweeView
    android:id="@+id/my_image_view"
    android:layout_width="20dp"
    android:layout_height="wrap_content"
    fresco:viewAspectRatio="1.33" />
```

You can read more about Fresco's capabilities in the [[Fresco docs|https://frescolib.org/docs/index.html]].

## Getting the underlying Bitmap out of a DraweeView
Getting the bitmap out of a SimpleDraweeView requires working with the `ImagePipeline` instead of the `DraweeView` itself. The code below shows how to get a bitmap out of the `ImagePipeline`, which comes in useful when you want to share an image with another user.
```java
ImagePipeline imagePipeline = Fresco.getImagePipeline();

ImageRequest imageRequest = ImageRequestBuilder
       .newBuilderWithSource(imageUri)
       .setRequestPriority(Priority.HIGH)
       .setLowestPermittedRequestLevel(ImageRequest.RequestLevel.FULL_FETCH)
       .build();

DataSource<CloseableReference<CloseableImage>> dataSource =
       imagePipeline.fetchDecodedImage(imageRequest, mContext);

// Do not close the data source right after subscribe(): the fetch is asynchronous,
// and DataSource.close() cancels the ongoing request. BaseDataSubscriber
// (and BaseBitmapDataSubscriber) closes the data source automatically after
// onNewResultImpl() is called.
dataSource.subscribe(new BaseBitmapDataSubscriber() {
   @Override
   public void onNewResultImpl(@Nullable Bitmap bitmap) {
       if (bitmap == null) {
           Log.d(TAG, "Bitmap data source returned success, but bitmap null.");
           return;
       }
       // The bitmap provided to this method is only guaranteed to be around
       // for the lifespan of this method. The image pipeline frees the
       // bitmap's memory after this method has completed.
       //
       // This is fine when passing the bitmap to a system process as
       // Android automatically creates a copy.
       //
       // If you need to keep the bitmap around, look into using a
       // BaseDataSubscriber instead of a BaseBitmapDataSubscriber.
   }

   @Override
   public void onFailureImpl(DataSource dataSource) {
       // No cleanup required here
   }
}, CallerThreadExecutor.getInstance());
```

See the Fresco [DataSources and DataSubscribers guide](https://frescolib.org/docs/datasources-datasubscribers.html) for details on when you must close a data source yourself.

## Sharing an Image from Fresco

Make sure to add the following permissions to your `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

**Note:** The permissions model has changed starting in Marshmallow. If your `targetSdkVersion` >= `23` and you are running on a Marshmallow (or later) device, you may need to [[enable runtime permissions|Managing-Runtime-Permissions-with-PermissionsDispatcher]]. You can also read more about the [[runtime permissions changes here|Understanding-App-Permissions#runtime-permissions]].

To share an image from Fresco, you first need to [get the bitmap](#getting-the-underlying-bitmap-out-of-a-draweeview) from the `ImagePipeline`. Then you can use the following code to save the bitmap to the Media image store and pass the path into a share intent.

> **Deprecated:** `MediaStore.Images.Media.insertImage(...)` was [deprecated in API level 29](https://developer.android.com/reference/android/provider/MediaStore.Images.Media#insertImage(android.content.ContentResolver,%20android.graphics.Bitmap,%20java.lang.String,%20java.lang.String)) (Android 10). For apps whose `targetSdkVersion` is 29 or higher, when running on Android 10 (API 29) or higher, insert media entries via `ContentResolver.insert(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, values)` with `ContentValues` (including `MediaStore.MediaColumns.RELATIVE_PATH` and `IS_PENDING`) instead — see the [MediaStore reference](https://developer.android.com/reference/android/provider/MediaStore) for the modern scoped-storage flow.

```java
public void shareBitmap(Bitmap bitmap) {
   String path = MediaStore.Images.Media.insertImage(mContext.getContentResolver(),
                                                     bitmap, "Image Description", null);
   Uri bmpUri = Uri.parse(path);
   Intent shareIntent = new Intent(Intent.ACTION_SEND);
   shareIntent.putExtra(Intent.EXTRA_STREAM, bmpUri);
   shareIntent.setType("image/*");

   mContext.startActivity(Intent.createChooser(shareIntent, "Share Image"));
}
```
See the [[guide on sharing|Sharing-Content-with-Intents]] if you want to read more about the different sharing options.

## Gotchas
Make sure you review the list of [[gotchas|https://frescolib.org/docs/gotchas.html]] in the Fresco documentation. The most notable one is to avoid `ImageView` methods and properties when dealing with a `DraweeView` (even though `DraweeView` extends `ImageView`).
*  Don't call ImageView methods `setImageBitmap`, `setImageDrawable`, etc as this will wipe out the `DraweeHierarchy`
*  Don't set `ImageView` properties like `scaleType`, `src`, etc. Instead use the DraweeView counterparts for these properties.

## References
* http://frescolib.org/index.html
* https://code.facebook.com/posts/366199913563917/introducing-fresco-a-new-image-library-for-android/
* https://github.com/facebook/fresco
* http://www.nurne.com/2012/07/android-how-to-attach-image-file-from.html
* http://www.birdcommunication.in/attach-image-android.php

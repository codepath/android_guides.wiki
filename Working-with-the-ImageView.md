## Overview

Typically, images are displayed using the built-in image view. This view takes care of the loading and optimizing of the image, freeing you to focus on app-specific details like the layout and content. 

In this guide, we will take a look at how to use an ImageView, how to manipulate bitmaps, learn about the different density folders and more.

## Usage

At the simplest level, an [ImageView](https://developer.android.com/reference/android/widget/ImageView) is simply a view you embed within an XML layout that is used to display an image (or any drawable) on the screen. The ImageView looks like this in `res/layout/activity_main.xml`:

```xml
<ImageView
    android:id="@+id/image"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:scaleType="center"
    android:src="@drawable/my_image" />
```

The ImageView handles all the loading and scaling of the image for you. Note the [scaleType attribute](https://developer.android.com/reference/android/widget/ImageView.ScaleType) which defines how the images will be scaled to fit in your layout. In the example, using scaleType "center", the image will be displayed at its native resolution and centered in the view, regardless of how much space the view consumes.

### Sizing ImageView Controls

By default, contents of an ImageView control are of a certain size -- usually the size of the image dimensions. They can also be bounded by their layout_width and layout_height attributes:  

```xml
<ImageView
    android:layout_width="50dp"
    android:layout_height="50dp"
    android:scaleType="fitXY"
    ...
/>
```

The `scaleType` above has been set to `fitXY` which sets the height and the width up or down to fit the maximum dimensions specified. 

Fixing the width and height however means that the proportions of the width and height of the original image, known as the aspect ratio, will be altered.  We can take advantage of the [adjustViewBounds](https://developer.android.com/reference/android/widget/ImageView#attr_android:adjustViewBounds) parameter to preserve this aspect ratio.  However, we must either allow the height and/or width to be adjustable (i.e. by using `maxWidth` and using `wrap_content` for the dimension).  Otherwise, the dimensions cannot be readjusted to meet the required aspect ratio.

```xml
<ImageView
    android:layout_width="50dp"
    android:layout_height="wrap_content"
    android:scaleType="fitXY"
    android:adjustViewBounds="true"
    ...
/>
```

By combining these properties together we can control the rough size of the image and still adjust the image according to the proper aspect ratio.

We can also size an `ImageView` at runtime within our Java source code by modifying the `width` or `height` inside `getLayoutParams()` for the view: 

```java
imageView.getLayoutParams().height = 100; // OR
imageView.getLayoutParams().width = 100;
```

```kotlin
imageView.getLayoutParams().height = 100 // OR
imageView.getLayoutParams().width = 100
```

In certain cases, the image needs to be scaled to fit the parent view's width and the height should be adjusted proportionally. We can achieve this using an extended [ResizableImageView](https://stackoverflow.com/a/12283909/313399) class as described in the post.

### Scale Types

An ImageView can display an image differently based on the `scaleType` provided. Above we discussed the `fitXY` type along with `adjustViewBounds` to match the aspect ratio of the drawable. The following is a list of all the most common types:

| Scale Type | Description |
| ---------- | ----------- |
| center     | Displays the image centered in the view with no scaling. |
| centerCrop | Scales the image such that both the x and y dimensions are greater than or equal to the view, while maintaining the image aspect ratio; centers the image in the view. |
| centerInside | Scales the image to fit inside the view, while maintaining the image aspect ratio. If the image is already smaller than the view, then this is the same as center. |
| fitCenter | Scales the image to fit inside the view, while maintaining the image aspect ratio. At least one axis will exactly match the view, and the result is centered inside the view. |
| fitStart | Same as fitCenter but aligned to the top left of the view. |
| fitEnd   | Same as fitCenter but aligned to the bottom right of the view. |
| fitXY | Scales the x and y dimensions to exactly match the view size; does not maintain the image aspect ratio. |
| matrix | Scales the image using a supplied Matrix class. The matrix can be supplied using the setImageMatrix method. A Matrix class can be used to apply transformations such as rotations to an image. |

**Note:** The `fitXY` scale type allows you to set the exact size of the image in your layout. However, be mindful of potential distortions of the image due to scaling. If you’re creating a photo-viewing application, you will probably want to use the `center` or `fitCenter` scale types.

<img src="https://images.thoughtbot.com/blog-vellum-image-uploads/wDbiaqGSQyyErtXGSh6w_scaletype.png" width="600"/>

Refer to this [ImageView ScaleType visual guide](https://thoughtbot.com/blog/android-imageview-scaletype-a-visual-guide) for additional reference. **Remember** that if you wish to match the aspect ratio of the actual drawable, `adjustViewBounds=true` must be declared along with not defining an explicit width and/or height.

### Supporting Multiple Densities

Since Android has so many different screen sizes, resolutions and densities, there is a [[powerful system for selecting the correct image asset|Understanding-App-Resources#introducing-alternate-resources]] for the correct device. There are specific drawable folders for each device density category including: ldpi (low), mdpi (medium), hdpi (high), and xhdpi (extra high). Notice that every app has folders for image drawables such as `drawable-mdpi` which is for "medium dots per inch". 

To create alternative bitmap drawables for different densities, you should follow the 3:4:6:8:12:16 scaling ratio between the six primary densities, per the [official screen densities guide](https://developer.android.com/training/multiscreen/screendensities). Refer to the chart below:

| Density  | DPI  | Example Device  | Scale  | Pixels        | 
|--------- |----  | ----------------| ------ | ----------   | 
| ldpi     | 120  | Galaxy Y        | 0.75x  | 1dp = 0.75px |
| mdpi     | 160  | Galaxy Tab      | 1.0x   | 1dp = 1px    |
| hdpi     | 240  | Galaxy S II	    | 1.5x   | 1dp = 1.5px  |
| xhdpi    | 320  | Nexus 4         | 2.0x   | 1dp = 2px    |
| xxhdpi   | 480  | Nexus 5         | 3.0x   | 1dp = 3px    |
| xxxhdpi  | 640  | Nexus 6         | 4.0x   | 1dp = 4px    |

This means that if you generate a 100x100 for mdpi (1x baseline), then you should generate the same resource in 150x150 for hdpi (1.5x), 200x200 image for xhdpi devices (2.0x), 300x300 image for xxhdpi (3.0x) and a 75x75 image for ldpi devices (0.75x). For icons and other illustrations, the official guide recommends [preferring vector drawables](https://developer.android.com/training/multiscreen/screendensities#vector-graphics), which scale to any density from a single file.

![Densities](https://developer.android.com/images/screens_support/screens-densities.png)

#### Generating density buckets

For app icons, Android Studio's built-in [Image Asset Studio](https://developer.android.com/studio/write/create-app-icons) generates the full set of density-specific icons from a single source image, and its [Vector Asset Studio](https://developer.android.com/studio/write/vector-asset-studio) imports SVGs as density-independent vector drawables. Older third-party tools such as the [Final Android Resizer](https://github.com/asystat/Final-Android-Resizer) can still batch-resize arbitrary bitmaps into density subfolders, but note that the project has been unmaintained since 2017.

Refer to the [screens support](https://developer.android.com/guide/practices/screens_support) reference for a more detailed look at supporting a wide range of devices. Also check out the [Material icons](https://m3.material.io/styles/icons/overview) guide for icon design details.

### Mipmaps and Drawables

Starting with Android 4.3, there is now an option to use the `res/mipmap` folder to store "mipmap" images. Mipmaps are most **commonly used for application icons** such as the launcher icon. To learn more, see the [put app icons in mipmap directories](https://developer.android.com/training/multiscreen/screendensities#mipmap) section of the official screen densities guide.

Mipmap image resources can then be accessed using the `@mipmap/ic_launcher` notation in place of `@drawable`. Placing icons in mipmap folders (rather than drawable) is considered a best practice because they can often be used at resolutions different from the device’s current density. For example, an `xxxhdpi` app icon might be used on the launcher for an `xxhdpi` device. Review this [post about preparing for the Nexus 6](https://android-developers.googleblog.com/2014/10/getting-your-apps-ready-for-nexus-6-and.html) which explains in more detail.

### Working with Bitmaps

We can change the bitmap displayed in an ImageView to a drawable resource with:

```java
ImageView image = findViewById(R.id.test_image);
image.setImageResource(R.drawable.test2);
```

```kotlin
val image: ImageView = findViewById(R.id.test_image)
image.setImageResource(R.drawable.test2)
```

or to any arbitrary bitmap with:

```java
ImageView image = findViewById(R.id.test_image);
// Decode an image file stored in the app's own internal storage directory
File imageFile = new File(getFilesDir(), "test2.png");
Bitmap bMap = BitmapFactory.decodeFile(imageFile.getAbsolutePath());
image.setImageBitmap(bMap);
```

```kotlin
val image: ImageView = findViewById(R.id.test_image)
// Decode an image file stored in the app's own internal storage directory
val imageFile = File(filesDir, "test2.png")
val bMap = BitmapFactory.decodeFile(imageFile.absolutePath)
image.setImageBitmap(bMap)
```

This example reads from [app-specific storage](https://developer.android.com/training/data-storage/app-specific), which your app "doesn't require any system permissions to read and write to". Don't hard-code shared-storage paths such as `/sdcard/...`: apps that target Android 10 (API level 29) and higher get [scoped access to external storage](https://developer.android.com/training/data-storage#scoped-storage) by default. If the user should choose the image, use the [photo picker](https://developer.android.com/training/data-storage/shared/photo-picker). It returns a content URI for the selected item, not a file path.

### Scaling a Bitmap

If we need to resize a Bitmap, we can call the [createScaledBitmap](https://developer.android.com/reference/android/graphics/Bitmap#createScaledBitmap(android.graphics.Bitmap,%20int,%20int,%20boolean)) method to resize any bitmap to our desired width and height:

```java
// Load a bitmap from the drawable folder
Bitmap bMap = BitmapFactory.decodeResource(getResources(), R.drawable.my_image);
// Resize the bitmap to 150x100 (width x height)
Bitmap bMapScaled = Bitmap.createScaledBitmap(bMap, 150, 100, true);
// Loads the resized Bitmap into an ImageView
ImageView image = findViewById(R.id.test_image);
image.setImageBitmap(bMapScaled);
```

```kotlin
// Load a bitmap from the drawable folder
val bMap = BitmapFactory.decodeResource(getResources(), R.drawable.my_image)
// Resize the bitmap to 150x100 (width x height)
val bMapScaled = Bitmap.createScaledBitmap(bMap, 150, 100, true)
// Loads the resized Bitmap into an ImageView
val image: ImageView = findViewById(R.id.test_image)
image.setImageBitmap(bMapScaled)
```

You often want to resize a bitmap but preserve the aspect ratio [using a BitmapScaler utility class](https://gist.github.com/nesquena/3885707fd3773c09f1bb) with code like this:

```java
public class BitmapScaler
{
	// Scale and maintain aspect ratio given a desired width
	// BitmapScaler.scaleToFitWidth(bitmap, 100);
	public static Bitmap scaleToFitWidth(Bitmap b, int width)
	{
		float factor = width / (float) b.getWidth();
		return Bitmap.createScaledBitmap(b, width, (int) (b.getHeight() * factor), true);
	}


	// Scale and maintain aspect ratio given a desired height
	// BitmapScaler.scaleToFitHeight(bitmap, 100);
	public static Bitmap scaleToFitHeight(Bitmap b, int height)
	{
		float factor = height / (float) b.getHeight();
		return Bitmap.createScaledBitmap(b, (int) (b.getWidth() * factor), height, true);
	}

	// ...
}
```

```kotlin
object BitmapScaler {
    // Scale and maintain aspect ratio given a desired width
    // BitmapScaler.scaleToFitWidth(bitmap, 100)
    fun scaleToFitWidth(b: Bitmap, width: Int): Bitmap {
        val factor = width / b.width.toFloat()
        return Bitmap.createScaledBitmap(b, width, (b.height * factor).toInt(), true)
    }
    // Scale and maintain aspect ratio given a desired height
    // BitmapScaler.scaleToFitHeight(bitmap, 100)
    fun scaleToFitHeight(b: Bitmap, height: Int): Bitmap {
        val factor = height / b.height.toFloat()
        return Bitmap.createScaledBitmap(b, (b.width * factor).toInt(), height, true)
    } // ...
}
```

In other cases, you may want to determine the device height or width in order to resize the image accordingly. Copy this [DeviceDimensionsHelper.java](https://gist.github.com/nesquena/318b6930aac3a56f96a4) utility class to `DeviceDimensionsHelper.java` in your project and use anywhere that you have a context to determine the screen dimensions:

```java
// Get height or width of screen at runtime
int screenWidth = DeviceDimensionsHelper.getDisplayWidth(this);
// Resize a Bitmap maintaining aspect ratio based on screen width
BitmapScaler.scaleToFitWidth(bitmap, screenWidth);
```

```kotlin
// Get height or width of screen at runtime
val screenWidth = DeviceDimensionsHelper.getDisplayWidth(this)
// Resize a Bitmap maintaining aspect ratio based on screen width
BitmapScaler.scaleToFitWidth(bitmap, screenWidth)
```

**Note**: Doing any type of scaling of images results in the loss of [EXIF](https://en.wikipedia.org/wiki/Exchangeable_image_file_format) metadata that includes info such as camera, rotation, date/time of the photo taken. The [`ExifInterface`](https://developer.android.com/reference/androidx/exifinterface/media/ExifInterface) class from the `androidx.exifinterface` library can read tags from the original file and write them onto the copy, but if you need this info or wish to upload it to some site, you should send the original file and not the downsampled version.

### Displaying SVG Images

Android now has [vector drawables](https://guides.codepath.org/android/Drawables#vector-drawables) support, which allows SVG files to be imported to a specific format.  SVG files can be automatically converted using Android Studio by going to `File` -> `New` -> `Vector Asset`.  Make sure to click `Local file (SVG, PSD)` to import the file.

## Printing Bitmap Images

Android can print images using the `PrintHelper` class. The following method sends a command to the printer to print a bitmap image.

```java
 private void doPhotoPrint(Bitmap bitmap) { 
        PrintHelper photoPrinter = new PrintHelper(this);
        photoPrinter.setScaleMode(PrintHelper.SCALE_MODE_FIT);
        photoPrinter.printBitmap("Hi 5 Photos Receipt", bitmap);
    }
```

```kotlin
 private fun doPhotoPrint(bitmap: Bitmap) {
        val photoPrinter = PrintHelper(this)
        photoPrinter.scaleMode = PrintHelper.SCALE_MODE_FIT
        photoPrinter.printBitmap("Hi 5 Photos Receipt", bitmap)
    }
```

## References

* <https://developer.android.com/reference/android/widget/ImageView>
* <https://developer.android.com/guide/practices/screens_support>
* <https://developer.android.com/training/multiscreen/screendensities>
* <https://thoughtbot.com/blog/android-imageview-scaletype-a-visual-guide>

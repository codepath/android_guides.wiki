## Overview

[Glide](https://github.com/bumptech/glide) is an Image Loader Library for Android developed by bumptech and is a library that is recommended by Google. It has been used in many Google open source projects including Google I/O 2014 official application.  It provides animated GIF support and handles image loading/caching.  

### Setup

Add to your `app/build.gradle.kts (:app)` file:

```gradle
dependencies {
  implementation("com.github.bumptech.glide:glide:5.0.9")
}
```

This single dependency is all that basic `Glide.with(...).load(...).into(...)` usage requires — the [GitHub README's setup instructions](https://github.com/bumptech/glide#download) show only the `implementation` line. Glide's annotation processor is needed only if you define an `AppGlideModule` to configure Glide (as the Configuration and OkHttp sections below do) or register components. Per [Glide's download & setup docs](https://bumptech.github.io/glide/doc/download-setup.html), Java projects add it with `annotationProcessor`, while Kotlin projects should use [KSP](https://developer.android.com/build/migrate-to-ksp) with the dedicated `ksp` artifact (`annotationProcessor` does not process Kotlin sources; `kapt` with the `compiler` artifact also works but KSP is the current guidance):

```gradle
// Java sources only
dependencies {
  annotationProcessor("com.github.bumptech.glide:compiler:5.0.9")
}
```

```gradle
// Kotlin sources: apply the KSP plugin ...
plugins {
  id("com.google.devtools.ksp")
}
// ... and use the ksp configuration with Glide's ksp artifact
dependencies {
  ksp("com.github.bumptech.glide:ksp:5.0.9")
}
```

To configure Glide, create a `MyAppGlideModule` that simply extends from `AppGlideModule` and has the `@GlideModule` annotation.  For now, the class is empty but later we will show how it can be used to set the default Bitmap format.  If you are upgrading from Glide v3, make sure you follow this step too:

```java
import com.bumptech.glide.annotation.GlideModule;
import com.bumptech.glide.module.AppGlideModule;

// new since Glide v4
@GlideModule
public final class MyAppGlideModule extends AppGlideModule {
  // leave empty for now
}
```
```kotlin
import com.bumptech.glide.annotation.GlideModule
import com.bumptech.glide.module.AppGlideModule

// new since Glide v4
@GlideModule
class MyAppGlideModule : AppGlideModule() { 
    // leave empty for now
}
```

Make sure to sync your project to Gradle before continuing.

### Basic Usage

If you are migrating from Glide v3, make sure to review [this guide](https://bumptech.github.io/glide/doc/migrating.html).  Use `Glide.with()` directly (the `GlideApp`-based generated API is deprecated as of Glide 4.14):

```java
Glide.with(context)
    .load("https://placehold.co/300.png")
    .into(ivImg);
```
```kotlin
Glide.with(context)
    .load("https://placehold.co/300.png")
    .into(ivImg)
```

### Advanced Usage

Resizing images with:

```java
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(300, 200)
    .into(ivImg);
```
```kotlin
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(300, 200)
    .into(ivImg)
```

Placeholder and error images:

```java
Glide.with(context)
    .load("https://placehold.co/300.png")
    .placeholder(R.drawable.placeholder)
    .error(R.drawable.imagenotfound)
    .into(ivImg);
```
```kotlin
Glide.with(context)
    .load("https://placehold.co/300.png")
    .placeholder(R.drawable.placeholder)
    .error(R.drawable.imagenotfound)
    .into(ivImg)
```

Cropping images with:

```java
Glide.with(context)
    .load("https://placehold.co/300.png")
    .centerCrop()
    .into(ivImg);
```


### Configuration

Modify your `MyAppGlideModule` to override applyOptions. For example, per [Glide's migration guide](https://bumptech.github.io/glide/doc/migrating.html), "To avoid the quality issues with RGB_565, Glide defaults to ARGB_8888", and you can restore the lower-memory Glide v3 behavior by changing the default request options:

```java
@GlideModule
public final class MyAppGlideModule extends AppGlideModule {
  @Override
  public void applyOptions(Context context, GlideBuilder builder) {
    // Since Glide v4 the default Bitmap format is ARGB_8888 (32 bits per pixel).
    // To trade quality for memory, prefer the 16-bit RGB_565 format, as Glide v3 did
    // (images that may have transparency are still decoded as ARGB_8888):

    builder.setDefaultRequestOptions(new RequestOptions().format(DecodeFormat.PREFER_RGB_565));
  }
}
```
```kotlin
@GlideModule
class MyAppGlideModule : AppGlideModule() {
    override fun applyOptions(context: Context, builder: GlideBuilder) {
        // Since Glide v4 the default Bitmap format is ARGB_8888 (32 bits per pixel).
        // To trade quality for memory, prefer the 16-bit RGB_565 format, as Glide v3 did
        // (images that may have transparency are still decoded as ARGB_8888):
        builder.setDefaultRequestOptions(RequestOptions().format(DecodeFormat.PREFER_RGB_565))
    }
}
```

### Resizing

Ideally, an image's dimensions would match exactly those of the `ImageView` in which it is being displayed, but as this is often not the case, care must be taken to resize and/or scale the image appropriately. Android's native support for this isn't robust, especially when displaying very large images (such as bitmaps returned from the camera) in smaller image views, which can often lead to errors (see Troubleshooting).

Glide automatically limits the size of the image it holds in memory to the `ImageView` dimensions. Picasso has the same ability, but requires a call to `fit()`. With Glide, if you _don't want_ the image to be automatically fitted to the `ImageView`, you can call `override(horizontalSize, verticalSize)`. This will resize the image before displaying it in the `ImageView` but _without_ respect to the image's aspect ratio:

```java
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(100, 200) // resizes the image to 100x200 pixels but does not respect aspect ratio
    .into(ivImg);
```
```kotlin
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(100, 200) // resizes the image to 100x200 pixels but does not respect aspect ratio
    .into(ivImg)
```

Resizing images in this way without respect to the original aspect ratio will often make the image appear skewed or distorted. In most cases, this should be avoided, and Glide offers two standard scaling transformation options to prevent this: `centerCrop` and `fitCenter`.

If you only want to resize one dimension, use `Target.SIZE_ORIGINAL` as a placeholder for the other dimension:

```java
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(100, Target.SIZE_ORIGINAL) // resizes width to 100, preserves original height, does not respect aspect ratio
    .into(ivImg);
```
```kotlin
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(100, Target.SIZE_ORIGINAL) // resizes width to 100, preserves original height, does not respect aspect ratio
    .into(ivImg)
```

#### `centerCrop()`

Calling `centerCrop()` scales the image so that it fills the requested bounds of the `ImageView` and then crops the extra. The `ImageView` will be filled completely, but the entire image might not be displayed.

```java
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(100, 200)
    .centerCrop() // scale to fill the ImageView and crop any extra
    .into(ivImg);
```
```kotlin
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(100, 200)
    .centerCrop() // scale to fill the ImageView and crop any extra
    .into(ivImg);
```

#### `fitCenter()`

Calling `fitCenter()` scales the image so that both dimensions are equal to or less than the requested bounds of the `ImageView`. The image will be displayed completely, but might not fill the entire `ImageView`.

```java
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(100, 200)
    .fitCenter() // scale to fit entire image within ImageView
    .into(ivImg);
```
```kotlin
Glide.with(context)
    .load("https://placehold.co/300.png")
    .override(100, 200)
    .fitCenter() // scale to fit entire image within ImageView
    .into(ivImg);
```

## Troubleshooting

### OutOfMemoryError Loading Errors

If an image or set of images aren't loading, make sure to check the Android monitor log in Android Studio. There's a good chance you might see an `java.lang.OutOfMemoryError "Failed to allocate a [...] byte allocation with [...] free bytes"` or a `Out of memory on a 51121168-byte allocation.`. This is quite common and means that **you are loading one or more large images** that have not been properly resized.

First, you have to find which image(s) being loaded are likely causing this error. For any given `Glide` .  call, we can fix this by **one or more of the following approaches**:

- Add an explicit width or height to the `ImageView` by setting `layout_width=500dp` in the layout file.
- Call `.override(width, height)` during the Glide load and explicitly set a width or height for the image such as: `Glide.with(...).load(imageUri).override(500, 500).into(...)`.
- Try removing `android:adjustViewBounds="true"` from your `ImageView` if present and if you not calling `.override()`
- Open up your static placeholder or error images and make sure their dimensions are relatively small (< 500px width). If not, resize those static images and save them back to your project.

Applying these tips to all of your Glide image loads should resolve any out of memory issues. As a fallback, you might want to open up your `AndroidManifest.xml` and then add `android:largeHeap` to your manifest:

```xml
<application
        android:name=".MyApplication"
        ...
        android:largeHeap="true"
        ...
```

Note that this is not generally a good idea, but can be used temporarily to trigger fewer out of memory errors.

### Loading Errors

If you experience errors loading images, you can create a `RequestListener<Drawable>` and pass it in via `Glide.listener()` to intercept errors:

```java
Glide.with(context)
        .load("https://placehold.co/300.png")
        .placeholder(R.drawable.placeholder)
        .error(R.drawable.imagenotfound)
        .listener(new RequestListener<Drawable>() {
            @Override
            public boolean onLoadFailed(@Nullable GlideException e, Object model, Target<Drawable> target, boolean isFirstResource) {
                // log exception
                Log.e("TAG", "Error loading image", e);
                return false; // important to return false so the error placeholder can be placed
            }

            @Override
            public boolean onResourceReady(Drawable resource, Object model, Target<Drawable> target, DataSource dataSource, boolean isFirstResource) {
                return false;
            }
        })
        .into(ivImg);
```
```kotlin
Glide.with(context)
    .load("https://placehold.co/300.png")
    .placeholder(R.drawable.placeholder)
    .error(R.drawable.imagenotfound)
    .listener(object : RequestListener<Drawable> {
        override fun onLoadFailed(
            e: GlideException?,
            model: Any,
            target: Target<Drawable>,
            isFirstResource: Boolean
        ): Boolean {
            // log exception
            Log.e("TAG", "Error loading image", e)
            return false // important to return false so the error placeholder can be placed
        }

        override fun onResourceReady(
            resource: Drawable,
            model: Any,
            target: Target<Drawable>,
            dataSource: DataSource,
            isFirstResource: Boolean
        ): Boolean {
            return false
        }
    })
    .into(ivImg)
```


## Transformations

Transformations are supported by an additional third-party library, [glide-transformations](https://github.com/wasabeef/glide-transformations). First, add the dependencies:

```gradle
dependencies {
    implementation("com.github.bumptech.glide:glide:5.0.9")
    implementation("jp.wasabeef:glide-transformations:4.3.0")
}
```
### Rounded Corners

```java
int radius = 30; // corner radius, higher value = more rounded
int margin = 10; // crop margin, set to 0 for corners with no crop
Glide.with(this)
        .load("https://placehold.co/300.png")
        .centerCrop() // scale image to fill the entire ImageView
        .transform(new RoundedCornersTransformation(radius, margin))
        .into(ivImg);
```
```kotlin
val radius = 30 // corner radius, higher value = more rounded
val margin = 10 // crop margin, set to 0 for corners with no crop
Glide.with(this)
        .load("https://placehold.co/300.png")
        .centerCrop() // scale image to fill the entire ImageView
        .transform(RoundedCornersTransformation(radius, margin))
        .into(ivImg)
```

### Crop

Circle crop:

```java
Glide.with(this)
        .load("https://placehold.co/300.png")
        .transform(new CircleCrop())
        .into(ivImg);
```
```kotlin
Glide.with(this)
        .load("https://placehold.co/300.png")
        .transform(CircleCrop())
        .into(ivImg)
```
### Effects

Blur:

```java
Glide.with(this)
        .load("https://placehold.co/300.png")
        .transform(new BlurTransformation())
        .into(ivImg);
```
```kotlin
Glide.with(this)
        .load("https://placehold.co/300.png")
        .transform(BlurTransformation())
        .into(ivImg)
```

Multiple transforms:

```java
Glide.with(this)
        .load("https://placehold.co/300.png")
        .transform(new MultiTransformation<Bitmap>(new BlurTransformation(25), new CircleCrop()))
        .into(ivImg);
```
```kotlin
Glide.with(this)
    .load("https://placehold.co/300.png")
    .transform(MultiTransformation(BlurTransformation(25), CircleCrop()))
    .into(ivImg)
```

- [List of available transformations](https://github.com/wasabeef/glide-transformations/blob/master/README.md#transformations-1)

## Advanced Usages

## Networking

By default, Glide uses [HttpUrlConnection](https://guides.codepath.com/android/sending-and-managing-network-requests#sending-an-http-request-the-hard-way) to handle network requests.  Integration libraries can be used to use Volley or OkHttp.  See [this guide](https://bumptech.github.io/glide/int/about.html) for more information.

### Using with OkHttp

There is a way to use Glide to use OkHttp instead, which may be useful if you need to do authenticated requests.  First, add the `okhttp3-integration` library as a dependency:

```gradle
dependencies {
  implementation("com.squareup.okhttp3:okhttp:4.12.0")
  implementation("com.github.bumptech.glide:okhttp3-integration:5.0.9")
}
```

By adding the `okhttp3-integration` module, an OkHttp instance will be internally created and registered.  A `OkHttpLibraryGlideModule` will be used to register this component with Glide.

#### Injecting OkHttpClient

If you already have a shared instance of OkHttpClient, you can define it in your custom `MyAppGlideModule` and exclude the use of `OkHttpLibraryGlideModule` by using the `@Excludes` annotation:

```java
@GlideModule
@Excludes(OkHttpLibraryGlideModule.class) // initialize OkHttp manually
public final class MyAppGlideModule extends AppGlideModule {

    @Override
    public void registerComponents(@NonNull Context context, @NonNull Glide glide, @NonNull Registry registry) {
        super.registerComponents(context, glide, registry);
        OkHttpClient okHttpClient = new OkHttpClient();
        registry.replace(GlideUrl.class, InputStream.class, new OkHttpUrlLoader.Factory(okHttpClient));
    }
}
```

See this [GitHub issue](https://github.com/bumptech/glide/issues/2002) for more context about how to inject an OkHttpClient through Dagger 2.

### ProGuard

Review [this section](https://github.com/bumptech/glide#proguard) if are configuring Glide for use with ProGuard.

## References

* <https://github.com/bumptech/glide>
* <https://inthecheesefactory.com/blog/get-to-know-glide-recommended-by-google/en>
* <http://www.androidtutorialshub.com/glide-image-loading-library-for-android-tutorial/>
* <https://futurestud.io/blog/glide-getting-started>
* <https://github.com/wasabeef/glide-transformations>
* <http://google-opensource.blogspot.com/2014/09/glide-30-media-management-library-for.html>
* <http://tutorialwing.com/android-glide-library-tutorial-example/>
* <http://vardhan-justlikethat.blogspot.com/2014/09/android-image-loading-libraries-picasso.html>
* <http://www.appance.com/glide-image-loading-and-caching-library-for-android/>
* <http://www.androidhive.info/2016/04/android-glide-image-library-building-image-gallery-app/>
* <https://medium.com/@vlonjatgashi/using-glide-with-kotlin-5e345b557547/>
* <https://bumptech.github.io/glide/doc/configuration.html#applications/>
* <http://www.androidcoding.in/2018/01/07/android-glide-tutorial-image-loading/>
* <https://tutorialwing.com/android-glide-library-in-kotlin-with-example/>

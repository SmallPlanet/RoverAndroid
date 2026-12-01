# On-demand delivery

Most of Rover's size is its native libraries. With [Play Feature Delivery](https://developer.android.com/guide/playcore/feature-delivery/on-demand), you can defer the download of the main Rover SDK until the user wants to make a connection.

On-demand downloads only work for apps installed from Google Play as an Android App Bundle (see
[Testing](#testing-on-demand-delivery) for local testing). Add Rover's repository as described in
[Maven](README.md#maven-recommended), then:

## 1. Create the on-demand module

In Android Studio: **File › New › New Module › Dynamic Feature**, named for example `rover`, with
**on demand** delivery.

The module's `build.gradle`:

```groovy
android {
    packaging {
        jniLibs {
            keepDebugSymbols += ['**/*.so']
        }
    }
}

dependencies {
    implementation 'com.smallplanet:roverandroid-native:<version>'
}
```

## 2. Update your app module

```groovy
android {
    defaultConfig {
        ndk { abiFilters 'arm64-v8a', 'armeabi-v7a' }
    }

    dynamicFeatures = [':rover']
}

dependencies {
    implementation 'com.smallplanet:roverandroid-ondemand:<version>'
}
```

If your on-demand module isn't named `rover`, tell Rover its name inside `<application>` in your app's
`AndroidManifest.xml`:

```xml
<meta-data
    android:name="com.smallplanet.roverandroid.ondemand.MODULE_NAME"
    android:value="your-module-name" />
```

## 3. Use RoverOnDemandApplication

Extend `RoverOnDemandApplication` instead of `RoverApplication`. It does everything
`RoverApplication` does, plus what on-demand delivery needs:

```kotlin
class ReferenceApplication : RoverOnDemandApplication()
```

If you provide Rover's `getPackageName()`/`getPackageManager()` overrides manually instead, keep them
and also add:

```kotlin
override fun attachBaseContext(base: Context) {
    super.attachBaseContext(base)
    RoverOnDemand.attachBaseContext(this)
}

override fun onCreate() {
    super.onCreate()
    RoverOnDemand.onCreate(this)
}
```

## 4. Download Rover's native libraries before configuring

Call `RoverOnDemand.install()` before the first `Rover.configure()`, e.g. when the user chooses to
connect a merchant. It downloads the libraries, shows Play's confirmation dialog when Play requires
one, and returns once Rover is ready. Everything after it is the usual Rover code:

```kotlin
lifecycleScope.launch {
    when (val result = RoverOnDemand.install(this@MainActivity)) {
        RoverInstallState.Installed -> Rover.configure(/* as usual */) { merchants, error -> }
        is RoverInstallState.Failed -> showError(result.errorCode) // a SplitInstallErrorCode
        else -> Unit // the user cancelled the download
    }
}
```

For a progress UI, collect `RoverOnDemand.installState` (`Pending`, `RequiresConfirmation`,
`Downloading(bytesDownloaded, totalBytes)`, `Installing`, `Installed`, `Canceled`, `Failed`).
`RoverOnDemand.isInstalled(context)` tells you whether the libraries are already on the device.

Other helpers:

- `RoverOnDemand.installInBackground(context)`: ask Play to download the libraries in the background
  with no UI, e.g. for users who used Rover before you switched to on-demand delivery.
- `RoverOnDemand.uninstall(context)`: ask Play to remove them, e.g. when a user turns receipt
  collection off. Play removes the module in the background, typically within a day.

## 5. Background collection

Keep your `Worker` class in your app module, and skip the run when the libraries aren't installed:

```kotlin
override suspend fun doWork(): Result {
    if (!RoverOnDemand.isInstalled(applicationContext)) return Result.success()
    return Rover.scheduleBackgroundCollections( /* as in Background Collection in README.md */ )
}
```

## Testing on-demand delivery

Installing from Android Studio doesn't support on-demand downloads. Use
[bundletool](https://developer.android.com/tools/bundletool) with local testing, which simulates
Play's download on a connected device. Before releasing, test the real download through Play's internal app sharing or an internal test track.

```sh
./gradlew :app:bundleDebug
bundletool build-apks --local-testing --overwrite --bundle=app/build/outputs/bundle/debug/app-debug.aab --output=app.apks
bundletool install-apks --apks=app.apks
```

## Native library packaging

Remember to disable stripping of Rover's native libraries in your on-demand module as well as your
app module. See [Native library packaging](README.md#native-library-packaging).

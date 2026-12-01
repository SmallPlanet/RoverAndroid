## Usage

```kotlin
import com.smallplanet.roverandroid.*

// Create a custom subclass of RoverApplication for you app
class ReferenceApplication(): RoverApplication() { }

// Alternatively, you can provide these two overrides manually
class ReferenceApplication(): Application() {
    override fun getPackageName(): String? {
        return Rover.getPackageName() ?: super.getPackageName()
    }
    override fun getPackageManager(): PackageManager {
        return Rover.getPackageManager(
            super.getPackageName(),
            super.getPackageManager()
        ) ?: super.getPackageManager()
    }
}

// If you call Rover.configure() late in your app startup process
// then it is advisable to add a call to Rover.primePackageManager()
// as early as possible.
```

```kotlin
// To interact with a Rover collector you provide a RoverDelegate. A minimal
// delegate would know when the collection is finished (either successfully or
// as a result of an error) and be able to process any receipts collected.
//
// IMPORTANT NOTE: Some delegate methods provide a callback. Collection will not continue
// until the callback is made.
class ReferenceDelegate(): RoverDelegate() {
    override fun roverDidFinish(sessionUUID: String,
						    		  resultsGzip: ByteArray,
                                error: String?,
                                userError: String?,
                                verboseError: String?) {
        if (error != null) {
            Log.d("RoverDelegate", "[${sessionUUID}] finished with error: ${error}")
        } else {
            Log.d("RoverDelegate", "[${sessionUUID}] finished")
        }
    }
    override fun roverDidCollect(sessionUUID: String,
                                 receipts: MutableList<Receipt>) {
        // Receipts will be passed to you in batches during the collection process
        Log.d("RoverDelegate", "[${sessionUUID}] captured ${receipts.size} receipts")
    }
}

```

```kotlin
// Note: You will need to call configure to provide your license key
// and receive the list of merchants you will be able to collect from.
// Each merchant will be an int identifier and a user facing name.
// You may call configure multiple times if you wish.
// The application context is used to get the cacheDir, 
// filesDir and the packageName. The fragment manager is used to
// display merchant login UI when required.
Rover.configure(
    "MY_ROVER_LICENSE_KEY",
    Rover.Environment.staging,
    "unknown",
    applicationContext, 
    supportFragmentManager) { merchants, error ->
	
}

// When you are ready to connect and collect from a merchant, call 
// Rover.collect() with the desired merchant id, the date back to
// which Rover should collect from, and your delegate instance
// to collect the results with
val formatter = SimpleDateFormat("dd-MM-yyyy", Locale.ENGLISH)
val fromDate: Date = formatter.parse("01-01-2020") ?: Date()

// 1. Create a new connection to a merchant
// userId: [optional] identifier you provide and passed through by Rover
// account: [optional] account name for this merchant to connect to (nil for new connection)
// merchantId: the identifier for the merchant to connect to (passed back in configure merchants array)
// fromDate: how far back you'd like to collect receipts
// collectItemInfo: [optional] collect extra information about items when possible (like UPC)
// isEphemeral: [optional] encrypt and store this connection locally to reconnect at later date
Rover.collect(
	userId = null,
	account = null,
	merchantId = MerchantId.gmail.rawValue,
	fromDate = fromDate,
	collectItemInfo = true,
	isEphemeral = false,
	delegate = ReferenceDelegate())

// 2. List current merchant connections
// connections: array of existing merchant connections
Rover.connections { connections ->
	
}

// 3. Recollect from an existing connection
Rover.collect(
	userId = null,
	account = connection.account,
	merchantId = MerchantId.gmail.rawValue,
	fromDate = connection.fromDate,
	collectItemInfo = true,
	isEphemeral = false,
	delegate = ReferenceDelegate())

// 4. Remove a connection
Rover.shared.remove(connection: connection) { }

```

### Background Collection

To perform collections in the background (via [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)) you need to perform the following steps.

- Create a Worker class in which you will call Rover.collect() on the connections you want to collect from.
- Schedule your Worker class for periodic work via WorkManager API

```
// Kotlin example for CoroutineWorker which will be called when it is time to process in the background
class BackgroundCollectionWorker(val context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result {
        return Rover.scheduleBackgroundCollections(
            {
                // Call Rover.collect() for the connections you want to refresh here. You can use
                // your own business logic to determine which connections are higher priority than
                // others and schedule them first.
                // NOTE: it is important then Rover.configure() is called before collections
                // are scheduled.
                Rover.configure(
                    "MY_ROVER_LICENSE_KEY",
                    Rover.Environment.staging,
                    "unknown",
                    applicationContext, 
                    null) { merchants, error ->
	
                    Rover.connections { connections ->

                        // Perform collections for at more one connection; that connection should:
                        // - not be userInteractionRequired
                        // - have the oldest collection date
                        val distantPast = Date(Long.MIN_VALUE)
                        val filteredConnections = connections
                            .filter { it.userInteractionRequired == false }
                            .sortedWith { lhs, rhs ->
                                (lhs.attemptedDate ?: distantPast).compareTo(rhs.attemptedDate ?: distantPast)
                            }
                        for (connection in filteredConnections) {
                            Log.d("Rover", "Schedule collection on ${connection.merchantId}:${connection.account}")
                            Rover.collect(account = connection.account,
                                merchantId = connection.merchantId,
                                fromDate = connection.fromDate ?: Date(),
                                isEphemeral = false,
                                delegate = ReferenceDelegate())
                        }
                    }
                }
            },
            { connections ->
                // When all collections are completed this code will execute, allowing for
                // any clean up or reporting.
                Log.d("Rover", "Background collection finished for ${connections.size} connections")
            }
        )
    }
}

// Kotlin example for scheduling your BackgroundCollectionWorker class
// Schedule background collections via WorkManager API. A good place to call
// this is in the callback of Rover.configure()
val manager = WorkManager.getInstance(this.applicationContext)
val constraints = Constraints.Builder()
    .setRequiredNetworkType(NetworkType.CONNECTED)
    .setRequiresBatteryNotLow(true)
    .build()
val request = PeriodicWorkRequestBuilder<BackgroundCollectionWorker>(24, TimeUnit.HOURS)
    .setInitialDelay(24, TimeUnit.HOURS)
    .setConstraints(constraints)
    .build()
manager.enqueueUniquePeriodicWork("BackgroundCollectionWorker", ExistingPeriodicWorkPolicy.UPDATE, request)
    

```


## SDK Integration

Rover requires a `minSdk` of 24 and ships native libraries for `arm64-v8a` and `armeabi-v7a`.

### Maven (recommended)

Add Rover's repository in `settings.gradle`:

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url 'https://maven-smallplanet-com.s3.us-east-1.amazonaws.com'
            content { includeGroup 'com.smallplanet' }
        }
    }
}
```

Then add the dependency in your app module's `build.gradle`:

```groovy
dependencies {
    implementation 'com.smallplanet:roverandroid:<version>'
}
```

### On-demand delivery

Most of Rover's size is its native libraries. With [Play Feature Delivery](https://developer.android.com/guide/playcore/feature-delivery/on-demand), you can defer the download of the main Rover SDK until the user wants to make a connection.

On-demand downloads only work for apps installed from Google Play as an Android App Bundle (see
[Testing](#testing-on-demand-delivery) for local testing). Add Rover's repository as described in
[Maven](#maven-recommended), then:

#### 1. Create the on-demand module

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

#### 2. Update your app module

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

#### 3. Use RoverOnDemandApplication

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

#### 4. Download Rover's native libraries before configuring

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

#### 5. Background collection

Keep your `Worker` class in your app module, and skip the run when the libraries aren't installed:

```kotlin
override suspend fun doWork(): Result {
    if (!RoverOnDemand.isInstalled(applicationContext)) return Result.success()
    return Rover.scheduleBackgroundCollections( /* as in Background Collection above */ )
}
```

#### Testing on-demand delivery

Installing from Android Studio doesn't support on-demand downloads. Use
[bundletool](https://developer.android.com/tools/bundletool) with local testing, which simulates
Play's download on a connected device. Before releasing, test the real download through Play's internal app sharing or an internal test track.

```sh
./gradlew :app:bundleDebug
bundletool build-apks --local-testing --overwrite --bundle=app/build/outputs/bundle/debug/app-debug.aab --output=app.apks
bundletool install-apks --apks=app.apks
```

### Native library packaging

Android Studio strips native libraries when packaging an app, which leaves Rover's unusable. Disable
stripping for them in your app module's `build.gradle` (and in your on-demand module, if you use one):

```groovy
android {
    packaging {
        jniLibs {
            keepDebugSymbols += ['**/arm64-v8a/*.so', '**/armeabi-v7a/*.so']
        }
    }
}
```

### Disable SIGUSR1 breakpoints

By default, debugging in Android Studio will break on (any?) signal. [This is a well-known issue documented here](https://issuetracker.google.com/issues/240007217?pli=1). This is particularly annoying because usleep() is implemented using SIGUSR1 in the Android NDK. To work around this issue, you can make the following configuration change:

- Go to Run -> **Edit Configurations**
- Select the **Debugger** tab
- Select the **LLDB Post Attach Commands** tab
- Click the **+** button
- add ```process handle SIGUSR1 --pass true --stop false --notify true```


Latest version: v0.4.61

# Android-lite: HUAWEIVideo

android.jar: /usr/local/lib/android/sdk/platforms/android-38.0-beta1/android.jar
assets: 530 files in the APK, 0 under names that start with a dot
own APK kept for native code: 63M
dex2jar: patched NewTransformer.java into dex-ir-2.4.39.jar
dex2jar: 22 dex files -> 111531 classes
ctorfix: 476 interface-method calls fixed in 282 classes
ctorfix: 8 super calls on indirect superinterfaces routed through a direct one in 7 classes
ctorfix: static initialiser taken out of 10 annotation types (4 reads of their fields redirected)
ctorfix: 8 added constructors call Object() (their superclass is Object, which takes no arguments)
ctorfix: 26451 shared return tails copied onto their paths in 14030 methods
ctorfix: 10 methods with mixed-up value kinds repaired, 7767 with too small a max stack, 2225 new arrays given a slot of their own
ctorfix: 19 constructors put back in 16 classes
java library: 33 newer members added to dalvik/system/VMRuntime, java/net/NetworkInterface, java/util/Locale, libcore/io/BlockGuardOs, sun/misc/Unsafe
MobiVM boxing fix: ios/arm64/librobovm-core.a: 6 instructions changed (numbers near Integer.MAX_VALUE box without a crash)
MobiVM boxing fix: ios/arm64-simulator/librobovm-core.a: 6 instructions changed (numbers near Integer.MAX_VALUE box without a crash)
MobiVM boxing fix: ios/x86_64-simulator/librobovm-core.a: 2 instructions changed
MobiVM argument fix: ios/arm64/librobovm-core.a: 30 instructions changed (booleans, bytes, chars and shorts take their own size on the stack)
MobiVM argument fix: ios/arm64-simulator/librobovm-core.a: 30 instructions changed (booleans, bytes, chars and shorts take their own size on the stack)
app classes: 111517 (dropped 14 that the runtime provides)
native methods given Java bodies: 0; library loads routed: 102; threads given Android's stack size: 21; native methods with no stand-in: 2018
compat: 74 missing methods rewritten, 9 without helper, 31 classes absent from the rt
java resources: 313 files from the APK added to app.jar
coverage: 99.6% (496958 of 498907 framework uses), 138 missing classes, 433 missing members
## Not covered yet: Android classes in the app's code (uses; some may sit on paths it never takes)
- android.media.MediaDrm (87)
- android.app.Instrumentation (68)
- android.app.ActivityManager$ProcessErrorStateInfo (29)
- android.webkit.SslErrorHandler (24)
- android.net.LocalSocket (21)
- android.media.browse.MediaBrowser (19)
- android.renderscript.Allocation (19)
- android.net.Proxy (18)
- android.view.FrameMetrics (18)
- android.graphics.YuvImage (17)
- android.media.MediaScannerConnection (17)
- android.media.RemoteControlClient$MetadataEditor (17)
- android.net.http.SslError (16)
- android.database.AbstractWindowedCursor (15)
- android.location.GnssStatus (15)
- android.net.LocalServerSocket (14)
- android.media.RemoteControlClient (12)
- android.renderscript.ScriptIntrinsicBlur (12)
- android.media.ExifInterface (11)
- android.os.MemoryFile (10)
- android.renderscript.RenderScript (10)
- android.service.media.MediaBrowserService (10)

## Android key store

The app keeps keys in Android's key store. On iPhone they are kept in the app's private files, not in the Secure Enclave, and fingerprint or lock-screen limits on a key are not enforced.
verify: stack sizes recomputed in 30 classes
stack sizes recomputed in 30 classes; verify: 0 of 663865 app methods have code the JVM cannot map
lx: assembling on Linux failed (the Mac tries again):     W = struct.unpack_from(f"<{(hi - lo) // 4}I", img, lo) OverflowError: Python int too large to convert to C ssize_t 
autostub: 202 classes generated (164 overrides inherited from the runtime), 439 members added, 0 filled in
JDK classes used at run time that the iPhone runtime lacks: 0

## Linux test run (headless Android-lite)
exit 0
SUMMARY: FAIL (app errors logged)

## Steps
- `wait 3000` -> ok
- `shot 01-launch` -> saved 01-launch.png
- `dump 01-launch` -> saved 01-launch.tree.txt
- `wait 3000` -> ok
- `shot 02-later` -> saved 02-later.png

## Missing Android features hit

## App errors (first line of each)
- droid-crash: Application.attachBaseContext: java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException
- droid-crash: provider com.huawei.xcom.provider.InitProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
- droid-crash: provider com.huawei.video.boot.impl.oobe.privoder.OOBEProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.concurrent.ThreadPoolUtil
- droid-crash: provider com.huawei.component.localplay.impl.data.db.DbProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
- droid-crash: provider com.huawei.component.localplay.impl.data.db.DbUsageStatsProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
- droid-crash: provider com.huawei.ids.pdk.db.local.IdsProvider: java.lang.ExceptionInInitializerError
- droid-crash: Application.onCreate: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
- droid-crash: start com.huawei.himovie.ui.login.SplashScreenActivity: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
- droid-crash: onConfigurationChanged: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log

## Smoothness
- idle layouts: 0 in 1 s (0 views measured)
- idle main thread: longest task 0 ms, 0 over 16 ms
- full relayout: 0.0 ms, 6 views measured
- one-view relayout: 0.03 ms, 4 views measured

## Notes (system actions)

## Log (last 200 lines)
```
droid: start com.huawei.himovie density 3.0 screen 1170x2289
I/XCRunnerApp: attachBaseContext
I/XCRunnerApp: boot attachBaseContext
I/OM114RecordStartTime: record start app time : 1798633063985
droid-crash: Application.attachBaseContext: java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException
	at com.huawei.hvi.foundation.utils.log.Log.<clinit>(Unknown Source)
	at com.huawei.hvi.foundation.utils.executors.CommonExecutors.setAsyncExecutor(Unknown Source)
	at com.huawei.hvi.foundation.concurrent.ThreadPoolUtil.<clinit>(Unknown Source)
	at com.huawei.xcom.XCRunnerApp.attachBaseContext(Unknown Source)
	at android.app.Application.lab$attach(Application.java:38)
	at lab.droid.Droid$5.run(Droid.java:210)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:210)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.ClassNotFoundException: java.security.acl.NotOwnerException
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641)
	at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:188)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:525)
	... 10 more

W/HMSSDK_PushPreferences: get new sharedPreferences failed,start to get from context. 
droid-crash: provider com.huawei.xcom.provider.InitProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
	at iv2.n(Unknown Source)
	at com.huawei.xcom.provider.BaseInitProvider.initCrash(Unknown Source)
	at com.huawei.xcom.provider.BaseInitProvider.onCreate(Unknown Source)
	at android.content.ContentProvider.attachInfo(ContentProvider.java:22)
	at lab.droid.Droid$10.run(Droid.java:245)

## Not covered yet: Android parts the app called while running (calls)
- none: everything it called on the test run is covered

## Errors the runtime caught (the app kept going)
- provider com.huawei.xcom.provider.InitProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (3)
- Application.attachBaseContext: java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException (3)
- start com.huawei.himovie.ui.login.SplashScreenActivity: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2)
- provider com.huawei.video.boot.impl.oobe.privoder.OOBEProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.concurrent.ThreadPoolUtil (2)
- provider com.huawei.ids.pdk.db.local.IdsProvider: java.lang.ExceptionInInitializerError (2)
- provider com.huawei.component.localplay.impl.data.db.DbUsageStatsProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2)
- provider com.huawei.component.localplay.impl.data.db.DbProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2)
- onConfigurationChanged: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2)
- Application.onCreate: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2)
missing parts: 0 Android parts called but not translated; 20 errors caught; 78 native libraries; 99.6% of Android uses covered

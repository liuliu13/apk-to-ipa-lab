# Android-lite: Videos

android.jar: /usr/local/lib/android/sdk/platforms/android-38.0-beta1/android.jar
assets: 154 files in the APK, 0 under names that start with a dot
own APK kept for native code: 70M
dex2jar: patched NewTransformer.java into dex-ir-2.4.39.jar
dex2jar: 37 dex files -> 61847 classes
ctorfix: static initialiser taken out of 19 annotation types (53 reads of their fields redirected)
ctorfix: 4 added constructors call Object() (their superclass is Object, which takes no arguments)
ctorfix: 18808 shared return tails copied onto their paths in 10461 methods
ctorfix: 8 methods with mixed-up value kinds repaired, 0 with too small a max stack, 1478 new arrays given a slot of their own
ctorfix: 5 constructors put back in 4 classes
java library: 33 newer members added to dalvik/system/VMRuntime, java/net/NetworkInterface, java/util/Locale, libcore/io/BlockGuardOs, sun/misc/Unsafe
MobiVM boxing fix: ios/arm64/librobovm-core.a: 6 instructions changed (numbers near Integer.MAX_VALUE box without a crash)
MobiVM boxing fix: ios/arm64-simulator/librobovm-core.a: 6 instructions changed (numbers near Integer.MAX_VALUE box without a crash)
MobiVM boxing fix: ios/x86_64-simulator/librobovm-core.a: 2 instructions changed
MobiVM argument fix: ios/arm64/librobovm-core.a: 30 instructions changed (booleans, bytes, chars and shorts take their own size on the stack)
MobiVM argument fix: ios/arm64-simulator/librobovm-core.a: 30 instructions changed (booleans, bytes, chars and shorts take their own size on the stack)
app classes: 61844 (dropped 3 that the runtime provides)
native methods given Java bodies: 0; library loads routed: 74; threads given Android's stack size: 11; native methods with no stand-in: 981
compat: 24 missing methods rewritten, 10 without helper, 10 classes absent from the rt
java resources: 451 files from the APK added to app.jar
coverage: 99.4% (355383 of 357396 framework uses), 114 missing classes, 318 missing members
## Not covered yet: Android classes in the app's code (uses; some may sit on paths it never takes)
- android.media.MediaDrm (56)
- android.renderscript.Allocation (46)
- android.media.MediaParser (41)
- android.renderscript.ScriptIntrinsicBlur (39)
- android.app.ActivityManager$ProcessErrorStateInfo (33)
- android.net.Proxy (31)
- android.renderscript.RenderScript (26)
- android.webkit.SslErrorHandler (25)
- android.widget.AdapterViewFlipper (23)
- android.net.LocalSocket (21)
- android.inputmethodservice.Keyboard$Key (20)
- android.media.RemoteControlClient$MetadataEditor (18)
- dalvik.system.DexFile (17)
- android.app.Presentation (16)
- android.location.GnssStatus (15)
- android.net.http.SslError (15)
- android.net.LocalServerSocket (14)
- android.security.KeyPairGeneratorSpec$Builder (14)
- android.media.RemoteControlClient (13)
- android.media.browse.MediaBrowser (13)
- android.inputmethodservice.KeyboardView (11)
- android.renderscript.Element (11)

## Android key store

The app keeps keys in Android's key store. On iPhone they are kept in the app's private files, not in the Secure Enclave, and fingerprint or lock-screen limits on a key are not enforced.
verify: 0 of 393358 app methods have code the JVM cannot map
lx: translated and assembled on Linux (220M for both iPhone and Simulator)
autostub: 180 classes generated (201 overrides inherited from the runtime), 318 members added, 0 filled in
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
- android.webkit.WebView.setDataDirectorySuffix()

## App errors (first line of each)
- droid-crash: Application.onCreate: java.lang.UnsatisfiedLinkError: no mmkv in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib
- droid-crash: start com.heytap.yoli.splash.SplashActivity: java.lang.RuntimeException: can't create activity com.heytap.yoli.splash.SplashActivity

## Smoothness
- idle layouts: 0 in 1 s (0 views measured)
- idle main thread: longest task 0 ms, 0 over 16 ms
- full relayout: 0.0 ms, 3 views measured
- one-view relayout: 0.02 ms, 2 views measured

## Notes (system actions)

## Log (last 200 lines)
```
droid: start com.heytap.yoli density 3.0 screen 1170x2289
droid-gms: Play services stand-in ready (location, push, sign-in, billing on Apple's services)
droid-missing: android.webkit.WebView.setDataDirectorySuffix()
droid-crash: Application.onCreate: java.lang.UnsatisfiedLinkError: no mmkv in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib
	at java.base/java.lang.ClassLoader.loadLibrary(ClassLoader.java:2434)
	at java.base/java.lang.Runtime.loadLibrary0(Runtime.java:818)
	at java.base/java.lang.System.loadLibrary(System.java:2006)
	at lab.natives.Natives.loadLibrary(Natives.java:33)
	at com.tencent.mmkv.MMKV.doInitialize(Unknown Source)
	at com.tencent.mmkv.MMKV.initialize(Unknown Source)
	at com.tencent.mmkv.MMKV.initialize(Unknown Source)
	at com.heytap.yoli.appinstance.sp.SpManager.K(Unknown Source)
	at com.heytap.yoli.appinstance.sp.SpManager.v(Unknown Source)
	at com.heytap.yoli.appinstance.sp.SpManager.u(Unknown Source)
	at com.heytap.yoli.appinstance.sp.SpManager.f(Unknown Source)
	at v.o.k0.a1.b.r0(Unknown Source)
	at com.heytap.yoli.commoninterface.app.init.InitCheckHelper.m(Unknown Source)
	at com.heytap.yoli.commoninterface.app.init.InitCheckHelper.d(Unknown Source)
	at com.heytap.yoli.commoninterface.app.init.InitCheckHelper.a(Unknown Source)
	at com.heytap.yoli.commoninterface.app.init.InitTask.a(Unknown Source)
	at com.heytap.yoli.init.LaunchInitializer$d.a(Unknown Source)
	at com.heytap.yoli.commoninterface.app.init.InitTaskWrapper.a(Unknown Source)
	at com.heytap.yoli.commoninterface.app.init.InitDispatcher.h(Unknown Source)
	at com.heytap.yoli.init.LaunchInitializer.w(Unknown Source)
	at com.heytap.yoli.App.onCreate(Unknown Source)
	at lab.droid.Droid$8.run(Droid.java:224)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:224)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)

droid-crash: start com.heytap.yoli.splash.SplashActivity: java.lang.RuntimeException: can't create activity com.heytap.yoli.splash.SplashActivity
	at lab.droid.Droid$13.run(Droid.java:341)
	at lab.droid.Droid.guard(Droid.java:513)

## Not covered yet: Android parts the app called while running (calls)
- android.webkit.WebView.setDataDirectorySuffix() (2)

## Errors the runtime caught (the app kept going)
- start com.heytap.yoli.splash.SplashActivity: java.lang.RuntimeException: can't create activity com.heytap.yoli.splash.SplashActivity (3)
- Application.onCreate: java.lang.UnsatisfiedLinkError: no mmkv in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib (3)
missing parts: 1 Android part called but not translated; 6 errors caught; 51 native libraries; 99.4% of Android uses covered

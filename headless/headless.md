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
	at lab.droid.Droid.create(Droid.java:337)
	at lab.droid.Droid$12.run(Droid.java:295)
	at lab.droid.headless.HeadlessBackend.run0(HeadlessBackend.java:140)
	at lab.droid.headless.HeadlessBackend.run(HeadlessBackend.java:127)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.UnsatisfiedLinkError: no mmkv in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib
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
	at com.heytap.yoli.appinstance.sp.SpManager.x(Unknown Source)
	at com.heytap.yoli.appinstance.sp.SpManager.t(Unknown Source)
	at com.heytap.yoli.splash.SplashActivity.<init>(Unknown Source)
	at java.base/jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
	at java.base/jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:77)
	at java.base/jdk.internal.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.base/java.lang.reflect.Constructor.newInstanceWithCaller(Constructor.java:500)
	at java.base/java.lang.reflect.ReflectAccess.newInstance(ReflectAccess.java:128)
	at java.base/jdk.internal.reflect.ReflectionFactory.newInstance(ReflectionFactory.java:347)
	at java.base/java.lang.Class.newInstance(Class.java:647)
	at lab.droid.Droid$13.run(Droid.java:340)
	... 6 more

```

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
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.startProviders(Droid.java:237)
	at lab.droid.Droid.boot(Droid.java:216)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.ExceptionInInitializerError: Exception java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException [in thread "main"]
	at com.huawei.hvi.foundation.utils.log.Log.<clinit>(Unknown Source)
	at com.huawei.hvi.foundation.utils.executors.CommonExecutors.setAsyncExecutor(Unknown Source)
	at com.huawei.hvi.foundation.concurrent.ThreadPoolUtil.<clinit>(Unknown Source)
	at com.huawei.xcom.XCRunnerApp.attachBaseContext(Unknown Source)
	at android.app.Application.lab$attach(Application.java:38)
	at lab.droid.Droid$5.run(Droid.java:210)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:210)
	... 2 more

droid-crash: provider com.huawei.video.boot.impl.oobe.privoder.OOBEProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.concurrent.ThreadPoolUtil
	at com.huawei.video.boot.impl.oobe.privoder.OOBEProvider.onCreate(Unknown Source)
	at android.content.ContentProvider.attachInfo(ContentProvider.java:22)
	at lab.droid.Droid$10.run(Droid.java:245)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.startProviders(Droid.java:237)
	at lab.droid.Droid.boot(Droid.java:216)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.ExceptionInInitializerError: Exception java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException [in thread "main"]
	at com.huawei.hvi.foundation.utils.log.Log.<clinit>(Unknown Source)
	at com.huawei.hvi.foundation.utils.executors.CommonExecutors.setAsyncExecutor(Unknown Source)
	at com.huawei.hvi.foundation.concurrent.ThreadPoolUtil.<clinit>(Unknown Source)
	at com.huawei.xcom.XCRunnerApp.attachBaseContext(Unknown Source)
	at android.app.Application.lab$attach(Application.java:38)
	at lab.droid.Droid$5.run(Droid.java:210)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:210)
	... 2 more

I/com.huawei.agc.apms: APMS v1.4.4.502
droid-crash: provider com.huawei.component.localplay.impl.data.db.DbProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
	at z53.onCreate(Unknown Source)
	at android.database.sqlite.SQLiteOpenHelper.getDatabaseLocked(SQLiteOpenHelper.java:66)
	at android.database.sqlite.SQLiteOpenHelper.getReadableDatabase(SQLiteOpenHelper.java:37)
	at z53.getReadableDatabase(Unknown Source)
	at z53.<init>(Unknown Source)
	at z53.B(Unknown Source)
	at com.huawei.component.localplay.impl.data.db.DbProvider.onCreate(Unknown Source)
	at android.content.ContentProvider.attachInfo(ContentProvider.java:22)
	at lab.droid.Droid$10.run(Droid.java:245)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.startProviders(Droid.java:237)
	at lab.droid.Droid.boot(Droid.java:216)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.ExceptionInInitializerError: Exception java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException [in thread "main"]
	at com.huawei.hvi.foundation.utils.log.Log.<clinit>(Unknown Source)
	at com.huawei.hvi.foundation.utils.executors.CommonExecutors.setAsyncExecutor(Unknown Source)
	at com.huawei.hvi.foundation.concurrent.ThreadPoolUtil.<clinit>(Unknown Source)
	at com.huawei.xcom.XCRunnerApp.attachBaseContext(Unknown Source)
	at android.app.Application.lab$attach(Application.java:38)
	at lab.droid.Droid$5.run(Droid.java:210)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:210)
	... 2 more

droid-crash: provider com.huawei.component.localplay.impl.data.db.DbUsageStatsProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
	at z53.onCreate(Unknown Source)
	at android.database.sqlite.SQLiteOpenHelper.getDatabaseLocked(SQLiteOpenHelper.java:66)
	at android.database.sqlite.SQLiteOpenHelper.getReadableDatabase(SQLiteOpenHelper.java:37)
	at z53.getReadableDatabase(Unknown Source)
	at z53.<init>(Unknown Source)
	at z53.B(Unknown Source)
	at com.huawei.component.localplay.impl.data.db.DbUsageStatsProvider.onCreate(Unknown Source)
	at android.content.ContentProvider.attachInfo(ContentProvider.java:22)
	at lab.droid.Droid$10.run(Droid.java:245)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.startProviders(Droid.java:237)
	at lab.droid.Droid.boot(Droid.java:216)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.ExceptionInInitializerError: Exception java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException [in thread "main"]
	at com.huawei.hvi.foundation.utils.log.Log.<clinit>(Unknown Source)
	at com.huawei.hvi.foundation.utils.executors.CommonExecutors.setAsyncExecutor(Unknown Source)
	at com.huawei.hvi.foundation.concurrent.ThreadPoolUtil.<clinit>(Unknown Source)
	at com.huawei.xcom.XCRunnerApp.attachBaseContext(Unknown Source)
	at android.app.Application.lab$attach(Application.java:38)
	at lab.droid.Droid$5.run(Droid.java:210)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:210)
	... 2 more

E/MLInitializerProvider: MLInitializerProvider Done
droid-crash: provider com.huawei.ids.pdk.db.local.IdsProvider: java.lang.ExceptionInInitializerError
	at com.huawei.ids.pdk.db.local.IdsProvider.onCreate(Unknown Source)
	at android.content.ContentProvider.attachInfo(ContentProvider.java:22)
	at lab.droid.Droid$10.run(Droid.java:245)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.startProviders(Droid.java:237)
	at lab.droid.Droid.boot(Droid.java:216)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.NullPointerException: Cannot invoke "java.lang.Class.getDeclaredConstructor(java.lang.Class[])" because "this.mClass" is null
	at com.huawei.hiai.cloudpdk.utils.Reflect.create(Unknown Source)
	at com.huawei.ids.pdk.util.SystemPropertiesUtil.getProp(Unknown Source)
	at com.huawei.ids.pdk.util.SystemPropertiesUtil.isDebugOn(Unknown Source)
	at com.huawei.ids.pdk.util.IdsLog.<clinit>(Unknown Source)
	... 8 more

I/AGConnectProvider: AGConnectInitializeProvider#onCreate
I/AGConnectInstance: AGConnectInstance#initialize
W/AGC_Instance: agc sdk initialize
W/AGConnectServicesConfig: config is null, create new config
I/AGC_Registrar: getServices
I/AGC_Registrar: services:0
D/AGC_Instance: AGConnectInstanceImpl init
D/AGC_ServiceRepository: addService start
D/AGC_ServiceRepository: addService end
D/AGC_ServiceRepository: addService start
D/AGC_Instance: AGConnectInstanceImpl init end
I/AGC_Instance: initFinish callback start
I/AGC_Instance: AGC SDK initialize end
droid-gms: Play services stand-in ready (location, push, sign-in, billing on Apple's services)
droid-crash: Application.onCreate: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
	at com.huawei.hvi.foundation.deviceinfo.DeviceInfoUtils.checkIsThirdDevice(Unknown Source)
	at com.huawei.hvi.foundation.deviceinfo.DeviceInfoUtils.isThirdDevice(Unknown Source)
	at com.huawei.himovie.basecommon.utils.uimode.DefaultUiModeSwitch.<clinit>(Unknown Source)
	at com.huawei.xcom.XCRunnerApp.onCreate(Unknown Source)
	at lab.droid.Droid$8.run(Droid.java:224)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:224)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.ExceptionInInitializerError: Exception java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException [in thread "main"]
	at com.huawei.hvi.foundation.utils.log.Log.<clinit>(Unknown Source)
	at com.huawei.hvi.foundation.utils.executors.CommonExecutors.setAsyncExecutor(Unknown Source)
	at com.huawei.hvi.foundation.concurrent.ThreadPoolUtil.<clinit>(Unknown Source)
	at com.huawei.xcom.XCRunnerApp.attachBaseContext(Unknown Source)
	at android.app.Application.lab$attach(Application.java:38)
	at lab.droid.Droid$5.run(Droid.java:210)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:210)
	... 2 more

E/com.huawei.agc.apms: fail to load apm anr so library, no apms_ndk_anr in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib
droid-crash: start com.huawei.himovie.ui.login.SplashScreenActivity: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
	at com.huawei.vswidget.utils.FontsUtils.f(Unknown Source)
	at com.huawei.vswidget.utils.FontsUtils.<clinit>(Unknown Source)
	at com.huawei.video.boot.impl.ui.boot.BasePromptActivity.onCreate(Unknown Source)
	at com.huawei.himovie.ui.login.SplashScreenActivity.onCreate(Unknown Source)
	at android.app.Activity.performCreate(Activity.java:107)
	at lab.droid.Droid$13.run(Droid.java:354)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.create(Droid.java:337)
	at lab.droid.Droid$12.run(Droid.java:295)
	at lab.droid.headless.HeadlessBackend.run0(HeadlessBackend.java:140)
	at lab.droid.headless.HeadlessBackend.run(HeadlessBackend.java:127)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.ExceptionInInitializerError: Exception java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException [in thread "main"]
	at com.huawei.hvi.foundation.utils.log.Log.<clinit>(Unknown Source)
	at com.huawei.hvi.foundation.utils.executors.CommonExecutors.setAsyncExecutor(Unknown Source)
	at com.huawei.hvi.foundation.concurrent.ThreadPoolUtil.<clinit>(Unknown Source)
	at com.huawei.xcom.XCRunnerApp.attachBaseContext(Unknown Source)
	at android.app.Application.lab$attach(Application.java:38)
	at lab.droid.Droid$5.run(Droid.java:210)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:210)
	at lab.droid.Droid.start(Droid.java:58)
	... 1 more

droid-crash: onConfigurationChanged: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log
	at ptc.G(Unknown Source)
	at ptc.p0(Unknown Source)
	at ptc.<clinit>(Unknown Source)
	at com.huawei.video.boot.impl.ui.boot.BasePromptActivity.onConfigurationChanged(Unknown Source)
	at com.huawei.himovie.ui.login.SplashScreenActivity.onConfigurationChanged(Unknown Source)
	at lab.droid.Droid$26.run(Droid.java:555)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.screenChanged(Droid.java:555)
	at lab.droid.headless.HeadlessBackend$3.run(HeadlessBackend.java:101)
	at lab.droid.headless.HeadlessBackend.run0(HeadlessBackend.java:140)
	at lab.droid.headless.HeadlessBackend.run(HeadlessBackend.java:127)
	at lab.droid.headless.Main.main(Main.java:70)
Caused by: java.lang.ExceptionInInitializerError: Exception java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException [in thread "main"]
	at com.huawei.hvi.foundation.utils.log.Log.<clinit>(Unknown Source)
	at com.huawei.hvi.foundation.utils.executors.CommonExecutors.setAsyncExecutor(Unknown Source)
	at com.huawei.hvi.foundation.concurrent.ThreadPoolUtil.<clinit>(Unknown Source)
	at com.huawei.xcom.XCRunnerApp.attachBaseContext(Unknown Source)
	at android.app.Application.lab$attach(Application.java:38)
	at lab.droid.Droid$5.run(Droid.java:210)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:210)
	at lab.droid.Droid.start(Droid.java:58)
	... 1 more

droid: 1 widget provider(s) drawing their iPhone widgets
droid: widget com_huawei_himovie_widget_WelfareWidgetAnimProvider-small drawn 510x510 px, 3 place(s) to tap, in 121 ms
droid: widget com_huawei_himovie_widget_WelfareWidgetAnimProvider-medium drawn 1092x510 px, 3 place(s) to tap, in 37 ms
droid: widget com_huawei_himovie_widget_WelfareWidgetAnimProvider-large drawn 1092x1146 px, 3 place(s) to tap, in 67 ms
```

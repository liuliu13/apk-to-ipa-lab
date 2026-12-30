# Missing parts: @string/app_name_huawei

Stopped by: an error the runtime caught (Application.attachBaseContext: java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException | Caused by: java.lang.ExceptionInInitial). Fixable: yes, in the translator's Android runtime.

com.huawei.himovie 8.13.90.381 · converted 2026-12-30 12:17 UTC · [run](https://github.com/liuliu13/apk-to-ipa-lab/actions/runs/52747063172)

**0 Android parts called but not translated; 20 errors caught; 78 native libraries; 99.6% of Android uses covered**

These are the parts of the app the translator could not turn into working iPhone code. To get them covered, copy the block at the end and send it to Claude.

## Phone-wide jobs that became part of iPhone

- Home screen widgets: iPhone widgets (small, medium, large). They show what the app last drew, refreshed when the app draws again or every 15 minutes; a tap opens the app at what was tapped (a button that works quietly on Android, like 'add one', opens the app too). Moving parts (lists that scroll, flipping pages, clocks that tick) show as a still picture. Needs a Mac build (the widget part is Swift).
- Share target: an entry in the iPhone share sheet, which runs the app's sharing screen. Work it starts after the sheet closes (a long upload) may be stopped by iPhone. It carries its own copy of the app's program (about 45 MB more in the IPA).

## Errors the runtime caught

- Application.attachBaseContext: java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException (3x)
- provider com.huawei.xcom.provider.InitProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (3x)
- provider com.huawei.video.boot.impl.oobe.privoder.OOBEProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.concurrent.ThreadPoolUtil (2x)
- provider com.huawei.component.localplay.impl.data.db.DbProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2x)
- provider com.huawei.component.localplay.impl.data.db.DbUsageStatsProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2x)
- provider com.huawei.ids.pdk.db.local.IdsProvider: java.lang.ExceptionInInitializerError (2x)
- Application.onCreate: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2x)
- start com.huawei.himovie.ui.login.SplashScreenActivity: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2x)
- onConfigurationChanged: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log (2x)

## In the app's code but not reached on the test run

These are stand-ins too; they matter when a screen the test didn't open uses them.

- `android.app.Activity.createPendingResult()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.createPendingResult, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperCreatePendingResult
- `android.app.Activity.finishActivityFromChild()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.finishActivityFromChild, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperFinishActivityFromChild
- `android.app.Activity.finishFromChild()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.finishFromChild, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperFinishFromChild
- `android.app.Activity.getChangingConfigurations()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.getChangingConfigurations, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperGetChangingConfigurations
- `android.app.Activity.getContentScene()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.getContentScene, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperGetContentScene
- `android.app.Activity.getContentTransitionManager()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.getContentTransitionManager, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperGetContentTransitionManager
- `android.app.Activity.getLoaderManager()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.getLoaderManager, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperGetLoaderManager
- `android.app.Activity.getMaxNumPictureInPictureActions()` from k25.a, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.getMaxNumPictureInPictureActions
- `android.app.Activity.getVoiceInteractor()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.getVoiceInteractor, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperGetVoiceInteractor
- `android.app.Activity.isActivityTransitionRunning()` from v25.a, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.isActivityTransitionRunning
- `android.app.Activity.isImmersive()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.isImmersive, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperIsImmersive
- `android.app.Activity.isVoiceInteractionRoot()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.isVoiceInteractionRoot, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperIsVoiceInteractionRoot
- `android.app.Activity.navigateUpToFromChild()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.navigateUpToFromChild, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperNavigateUpToFromChild
- `android.app.Activity.onChildTitleChanged()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onChildTitleChanged, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnChildTitleChanged
- `android.app.Activity.onContextMenuClosed()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onContextMenuClosed, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnContextMenuClosed
- `android.app.Activity.onCreateDescription()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onCreateDescription, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnCreateDescription
- `android.app.Activity.onCreateNavigateUpTaskStack()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onCreateNavigateUpTaskStack, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnCreateNavigateUpTaskStack
- `android.app.Activity.onCreateThumbnail()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onCreateThumbnail, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnCreateThumbnail
- `android.app.Activity.onEnterAnimationComplete()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onEnterAnimationComplete, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnEnterAnimationComplete
- `android.app.Activity.onLocalVoiceInteractionStarted()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onLocalVoiceInteractionStarted, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnLocalVoiceInteractionStarted
- `android.app.Activity.onLocalVoiceInteractionStopped()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onLocalVoiceInteractionStopped, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnLocalVoiceInteractionStopped
- `android.app.Activity.onMultiWindowModeChanged()` from c25.a, com.volcengine.playlet.activity.GenerateProxyActivity.onMultiWindowModeChanged
- `android.app.Activity.onNavigateUpFromChild()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onNavigateUpFromChild, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnNavigateUpFromChild
- `android.app.Activity.onPostCreate()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onPostCreate, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnPostCreate
- `android.app.Activity.onPrepareNavigateUpTaskStack()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onPrepareNavigateUpTaskStack, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnPrepareNavigateUpTaskStack
- `android.app.Activity.onProvideAssistContent()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onProvideAssistContent, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnProvideAssistContent
- `android.app.Activity.onProvideAssistData()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onProvideAssistData, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnProvideAssistData
- `android.app.Activity.onProvideKeyboardShortcuts()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onProvideKeyboardShortcuts, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnProvideKeyboardShortcuts
- `android.app.Activity.onProvideReferrer()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onProvideReferrer, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnProvideReferrer
- `android.app.Activity.onRestoreInstanceState()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onRestoreInstanceState, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnRestoreInstanceState
- `android.app.Activity.onSaveInstanceState()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onSaveInstanceState, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnSaveInstanceState
- `android.app.Activity.onStateNotSaved()` from com.volcengine.playlet.activity.GenerateProxyActivity.onStateNotSaved, com.volcengine.playlet.activity.GenerateProxyActivity.zeusSuperOnStateNotSaved
- `android.app.Activity.onVisibleBehindCanceled()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.onVisibleBehindCanceled, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperOnVisibleBehindCanceled
- `android.app.Activity.releaseInstance()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.releaseInstance, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperReleaseInstance
- `android.app.Activity.requestDragAndDropPermissions()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.requestDragAndDropPermissions, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperRequestDragAndDropPermissions
- `android.app.Activity.requestVisibleBehind()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.requestVisibleBehind, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperRequestVisibleBehind
- `android.app.Activity.setContentTransitionManager()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.setContentTransitionManager, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperSetContentTransitionManager
- `android.app.Activity.setEnterSharedElementCallback()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.setEnterSharedElementCallback, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperSetEnterSharedElementCallback
- `android.app.Activity.setExitSharedElementCallback()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.setExitSharedElementCallback, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperSetExitSharedElementCallback
- `android.app.Activity.setInheritShowWhenLocked()` from com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.setInheritShowWhenLocked, com.volcengine.playlet.activity.GenerateProxyAppCompatActivity.zeusSuperSetInheritShowWhenLocked
- ... and 260 more (all in gaps.json)

## Android classes the runtime lacks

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
- android.view.WindowInsetsAnimationController (10)
- android.app.SharedElementCallback (8)
- android.location.GpsSatellite (8)
- android.net.SSLCertificateSocketFactory (8)
- android.telephony.CellSignalStrengthLte (8)
- android.telephony.SignalStrength (8)
- android.view.inspector.PropertyReader (8)
- android.webkit.ServiceWorkerWebSettings (8)
- android.icu.text.DateFormat$HourCycle (7)
- android.media.MediaDrm$ProvisionRequest (7)
- android.os.SharedMemory (7)
- android.renderscript.Type$Builder (7)
- android.telephony.CellSignalStrengthNr (7)
- android.graphics.Movie (6)
- android.media.MediaDrm$KeyRequest (6)
- android.renderscript.Element (6)
- android.telephony.SubscriptionManager (6)
- android.view.inspector.PropertyMapper (6)
- ... and 98 more (all in gaps.json)

## Java parts missing on iPhone

- backport  org/threeten/bp/ (java.time: the ThreeTen backport, BSD licence)
- NO HELPER  java/lang/Float.max(FF)F  x1
- NO HELPER  java/lang/Float.min(FF)F  x2
- NO HELPER  java/math/BigInteger.longValueExact()J  x1
- NO HELPER  java/security/PrivateKey.destroy()V  x1
- NO HELPER  java/security/cert/PKIXCertPathChecker.check(Ljava/security/cert/Certificate;)V  x1
- NO HELPER  java/util/zip/ZipFile.<init>(Ljava/io/File;Ljava/nio/charset/Charset;)V  x3
- NO HELPER  java/util/zip/ZipFile.<init>(Ljava/lang/String;Ljava/nio/charset/Charset;)V  x2
- NO HELPER  java/util/zip/ZipInputStream.<init>(Ljava/io/InputStream;Ljava/nio/charset/Charset;)V  x1
- NO HELPER  javax/net/ssl/SSLParameters.setEndpointIdentificationAlgorithm(Ljava/lang/String;)V  x1
- class not in rt  java/awt/Color  x6
- class not in rt  java/awt/Font  x4
- class not in rt  java/awt/Point  x1
- class not in rt  java/awt/Rectangle  x1
- class not in rt  java/beans/ConstructorProperties  x1
- class not in rt  java/beans/Transient  x1
- class not in rt  java/security/cert/Extension  x5
- class not in rt  java/security/cert/PKIXRevocationChecker  x9
- class not in rt  javax/annotation/meta/When  x4
- class not in rt  javax/microedition/khronos/egl/EGL10  x98
- class not in rt  javax/microedition/khronos/egl/EGLContext  x9
- class not in rt  javax/microedition/khronos/opengles/GL10  x73
- class not in rt  javax/microedition/khronos/opengles/GL11  x18
- class not in rt  javax/money/CurrencyUnit  x1
- class not in rt  javax/money/Monetary  x1
- class not in rt  javax/naming/directory/Attribute  x1
- class not in rt  javax/naming/directory/Attributes  x1
- class not in rt  javax/naming/directory/DirContext  x1
- class not in rt  javax/naming/directory/InitialDirContext  x1
- class not in rt  javax/portlet/ActionRequest  x6
- class not in rt  javax/servlet/ServletContext  x2
- class not in rt  javax/servlet/ServletContextEvent  x2
- class not in rt  javax/servlet/ServletOutputStream  x1
- class not in rt  javax/servlet/http/HttpServletRequest  x10
- class not in rt  javax/servlet/http/HttpServletResponse  x7
- class not in rt  javax/ws/rs/WebApplicationException  x2
- class not in rt  javax/ws/rs/core/Configuration  x5
- class not in rt  javax/ws/rs/core/FeatureContext  x5
- class not in rt  javax/ws/rs/core/MediaType  x1
- class not in rt  javax/ws/rs/ext/ContextResolver  x1
- ... and 1 more (all in gaps.json)

## Native libraries

- `libDmSdk.so`
- `libDownloadProxy.so`
- `libEncryptorP.so`
- `libFlowReporter.so`
- `libImBase.so`
- `libImgoFfmpeg4.so`
- `libImgoHelp.so`
- `libImgoMediaPlayer_5.8.7.so`
- `libImgoexs.so`
- `libMMANDKSignature.so`
- `libMZSignature.so`
- `libOTTPR.so`
- `libOTTPR_CMyDot.so`
- `libOttCaInterface.so`
- `libOttSoftChinaDrm.so`
- `libad_crypto.so`
- `libaegissec.so`
- `libaliplayer.so`
- `libalixplayer.so`
- `libapminsighta.so`
- `libapminsightb.so`
- `libapms_ndk_anr.so`
- `libavif-jni.so`
- `libc++_shared.so`
- `libcrypto.1.1.so`
- `libcurl.so`
- `libdmpbase.so`
- `libdmsdk_android.so`
- `libdnautils.so`
- `libdownloader.so`
- `libdt_player_jni.so`
- `libeop.so`
- `libffmpeg.so`
- `libffmpeg_neon.so`
- `libgifimage.so`
- `libglide-webp.so`
- `libijiami_release01.so`
- `libijkffmpeg2.so`
- `libijkplayer2.so`
- `libijksdl2.so`
- ... and 38 more (all in gaps.json)

## Send this back

Copy everything in the box and send it to Claude to get these parts into the translator.

```text
APK2IPA missing-parts feedback v1
app: @string/app_name_huawei | package com.huawei.himovie | version 8.13.90.381 | sdk 24-32
converter: eb1626cbfd | 2026-12-30 12:17 UTC | https://github.com/liuliu13/apk-to-ipa-lab/actions/runs/52747063172
summary: 0 Android parts called but not translated; 20 errors caught; 78 native libraries; 99.6% of Android uses covered
verdict: Stopped by: an error the runtime caught (Application.attachBaseContext: java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException | Caused by: java.lang.ExceptionInInitial). Fixable: yes, in the translator's Android runtime.
errors:
  Application.attachBaseContext: java.lang.NoClassDefFoundError: java/security/acl/NotOwnerException x3
  provider com.huawei.xcom.provider.InitProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log x3
  provider com.huawei.video.boot.impl.oobe.privoder.OOBEProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.concurrent.ThreadPoolUtil x2
  provider com.huawei.component.localplay.impl.data.db.DbProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log x2
  provider com.huawei.component.localplay.impl.data.db.DbUsageStatsProvider: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log x2
  provider com.huawei.ids.pdk.db.local.IdsProvider: java.lang.ExceptionInInitializerError x2
  Application.onCreate: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log x2
  start com.huawei.himovie.ui.login.SplashScreenActivity: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log x2
  onConfigurationChanged: java.lang.NoClassDefFoundError: Could not initialize class com.huawei.hvi.foundation.utils.log.Log x2
reached-not-called:
  android.app.Activity.createPendingResult()
  android.app.Activity.finishActivityFromChild()
  android.app.Activity.finishFromChild()
  android.app.Activity.getChangingConfigurations()
  android.app.Activity.getContentScene()
  android.app.Activity.getContentTransitionManager()
  android.app.Activity.getLoaderManager()
  android.app.Activity.getMaxNumPictureInPictureActions()
  android.app.Activity.getVoiceInteractor()
  android.app.Activity.isActivityTransitionRunning()
  android.app.Activity.isImmersive()
  android.app.Activity.isVoiceInteractionRoot()
  android.app.Activity.navigateUpToFromChild()
  android.app.Activity.onChildTitleChanged()
  android.app.Activity.onContextMenuClosed()
  android.app.Activity.onCreateDescription()
  android.app.Activity.onCreateNavigateUpTaskStack()
  android.app.Activity.onCreateThumbnail()
  android.app.Activity.onEnterAnimationComplete()
  android.app.Activity.onLocalVoiceInteractionStarted()
  android.app.Activity.onLocalVoiceInteractionStopped()
  android.app.Activity.onMultiWindowModeChanged()
  android.app.Activity.onNavigateUpFromChild()
  android.app.Activity.onPostCreate()
  android.app.Activity.onPrepareNavigateUpTaskStack()
  android.app.Activity.onProvideAssistContent()
  android.app.Activity.onProvideAssistData()
  android.app.Activity.onProvideKeyboardShortcuts()
  android.app.Activity.onProvideReferrer()
  android.app.Activity.onRestoreInstanceState()
  android.app.Activity.onSaveInstanceState()
  android.app.Activity.onStateNotSaved()
  android.app.Activity.onVisibleBehindCanceled()
  android.app.Activity.releaseInstance()
  android.app.Activity.requestDragAndDropPermissions()
  android.app.Activity.requestVisibleBehind()
  android.app.Activity.setContentTransitionManager()
  android.app.Activity.setEnterSharedElementCallback()
  android.app.Activity.setExitSharedElementCallback()
  android.app.Activity.setInheritShowWhenLocked()
  ... and 260 more
missing-classes:
  android.media.MediaDrm (87)
  android.app.Instrumentation (68)
  android.app.ActivityManager$ProcessErrorStateInfo (29)
  android.webkit.SslErrorHandler (24)
  android.net.LocalSocket (21)
  android.media.browse.MediaBrowser (19)
  android.renderscript.Allocation (19)
  android.net.Proxy (18)
  android.view.FrameMetrics (18)
  android.graphics.YuvImage (17)
  android.media.MediaScannerConnection (17)
  android.media.RemoteControlClient$MetadataEditor (17)
  android.net.http.SslError (16)
  android.database.AbstractWindowedCursor (15)
  android.location.GnssStatus (15)
  android.net.LocalServerSocket (14)
  android.media.RemoteControlClient (12)
  android.renderscript.ScriptIntrinsicBlur (12)
  android.media.ExifInterface (11)
  android.os.MemoryFile (10)
  android.renderscript.RenderScript (10)
  android.service.media.MediaBrowserService (10)
  android.view.WindowInsetsAnimationController (10)
  android.app.SharedElementCallback (8)
  android.location.GpsSatellite (8)
  android.net.SSLCertificateSocketFactory (8)
  android.telephony.CellSignalStrengthLte (8)
  android.telephony.SignalStrength (8)
  android.view.inspector.PropertyReader (8)
  android.webkit.ServiceWorkerWebSettings (8)
  ... and 108 more
java:
  backport  org/threeten/bp/ (java.time: the ThreeTen backport, BSD licence)
  NO HELPER  java/lang/Float.max(FF)F  x1
  NO HELPER  java/lang/Float.min(FF)F  x2
  NO HELPER  java/math/BigInteger.longValueExact()J  x1
  NO HELPER  java/security/PrivateKey.destroy()V  x1
  NO HELPER  java/security/cert/PKIXCertPathChecker.check(Ljava/security/cert/Certificate;)V  x1
  NO HELPER  java/util/zip/ZipFile.<init>(Ljava/io/File;Ljava/nio/charset/Charset;)V  x3
  NO HELPER  java/util/zip/ZipFile.<init>(Ljava/lang/String;Ljava/nio/charset/Charset;)V  x2
  NO HELPER  java/util/zip/ZipInputStream.<init>(Ljava/io/InputStream;Ljava/nio/charset/Charset;)V  x1
  NO HELPER  javax/net/ssl/SSLParameters.setEndpointIdentificationAlgorithm(Ljava/lang/String;)V  x1
  class not in rt  java/awt/Color  x6
  class not in rt  java/awt/Font  x4
  class not in rt  java/awt/Point  x1
  class not in rt  java/awt/Rectangle  x1
  class not in rt  java/beans/ConstructorProperties  x1
  class not in rt  java/beans/Transient  x1
  class not in rt  java/security/cert/Extension  x5
  class not in rt  java/security/cert/PKIXRevocationChecker  x9
  class not in rt  javax/annotation/meta/When  x4
  class not in rt  javax/microedition/khronos/egl/EGL10  x98
  class not in rt  javax/microedition/khronos/egl/EGLContext  x9
  class not in rt  javax/microedition/khronos/opengles/GL10  x73
  class not in rt  javax/microedition/khronos/opengles/GL11  x18
  class not in rt  javax/money/CurrencyUnit  x1
  class not in rt  javax/money/Monetary  x1
  ... and 16 more
native:
  libDmSdk.so
  libDownloadProxy.so
  libEncryptorP.so
  libFlowReporter.so
  libImBase.so
  libImgoFfmpeg4.so
  libImgoHelp.so
  libImgoMediaPlayer_5.8.7.so
  libImgoexs.so
  libMMANDKSignature.so
  libMZSignature.so
  libOTTPR.so
  libOTTPR_CMyDot.so
  libOttCaInterface.so
  libOttSoftChinaDrm.so
  libad_crypto.so
  libaegissec.so
  libaliplayer.so
  libalixplayer.so
  libapminsighta.so
  libapminsightb.so
  libapms_ndk_anr.so
  libavif-jni.so
  libc++_shared.so
  libcrypto.1.1.so
  ... and 53 more
iphone-parts:
  Home screen widgets
  Share target
end
```

# Missing parts: Videos

Stopped by: native code (mmkv) that the Linux test run can't load. Fixable: yes on iPhone where the native-code translation covers that library.

com.heytap.yoli 40.6.4.1 · converted 2026-12-30 14:08 UTC · [run](https://github.com/liuliu13/apk-to-ipa-lab/actions/runs/52765562554)

**1 Android part called but not translated; 6 errors caught; 51 native libraries; 99.4% of Android uses covered**

These are the parts of the app the translator could not turn into working iPhone code. To get them covered, copy the block at the end and send it to Claude.

## Called while running, not translated

The app really used these on the Linux test run; each one did nothing and returned an empty value.

- `android.webkit.WebView.setDataDirectorySuffix()` (2x)

## Errors the runtime caught

- Application.onCreate: java.lang.UnsatisfiedLinkError: no mmkv in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib (3x)
- start com.heytap.yoli.splash.SplashActivity: java.lang.RuntimeException: can't create activity com.heytap.yoli.splash.SplashActivity (3x)

## In the app's code but not reached on the test run

These are stand-ins too; they matter when a screen the test didn't open uses them.

- `android.app.Activity.createPendingResult()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.createPendingResult, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.createPendingResult
- `android.app.Activity.finishActivityFromChild()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.finishActivityFromChild, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.finishActivityFromChild
- `android.app.Activity.finishFromChild()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.finishFromChild, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.finishFromChild
- `android.app.Activity.getChangingConfigurations()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.getChangingConfigurations, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.getChangingConfigurations
- `android.app.Activity.getContentScene()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.getContentScene, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.getContentScene
- `android.app.Activity.getContentTransitionManager()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.getContentTransitionManager, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.getContentTransitionManager
- `android.app.Activity.getLoaderManager()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.getLoaderManager, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.getLoaderManager
- `android.app.Activity.getMaxNumPictureInPictureActions()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.getMaxNumPictureInPictureActions, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.getMaxNumPictureInPictureActions
- `android.app.Activity.getVoiceInteractor()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.getVoiceInteractor, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.getVoiceInteractor
- `android.app.Activity.isActivityTransitionRunning()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.isActivityTransitionRunning, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.isActivityTransitionRunning
- `android.app.Activity.isImmersive()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.isImmersive, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.isImmersive
- `android.app.Activity.isVoiceInteractionRoot()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.isVoiceInteractionRoot, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.isVoiceInteractionRoot
- `android.app.Activity.navigateUpToFromChild()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.navigateUpToFromChild, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.navigateUpToFromChild
- `android.app.Activity.onChildTitleChanged()` from com.volcengine.zeus.activity.GenerateProxyActivity.onChildTitleChanged, com.volcengine.zeus.activity.GenerateProxyActivity.zeusSuperOnChildTitleChanged
- `android.app.Activity.onContextMenuClosed()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onContextMenuClosed, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onContextMenuClosed
- `android.app.Activity.onCreateDescription()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onCreateDescription, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onCreateDescription
- `android.app.Activity.onCreateNavigateUpTaskStack()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onCreateNavigateUpTaskStack, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onCreateNavigateUpTaskStack
- `android.app.Activity.onCreateThumbnail()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onCreateThumbnail, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onCreateThumbnail
- `android.app.Activity.onEnterAnimationComplete()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onEnterAnimationComplete, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onEnterAnimationComplete
- `android.app.Activity.onLocalVoiceInteractionStarted()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onLocalVoiceInteractionStarted, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onLocalVoiceInteractionStarted
- `android.app.Activity.onLocalVoiceInteractionStopped()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onLocalVoiceInteractionStopped, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onLocalVoiceInteractionStopped
- `android.app.Activity.onMultiWindowModeChanged()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onMultiWindowModeChanged, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onMultiWindowModeChanged
- `android.app.Activity.onNavigateUpFromChild()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onNavigateUpFromChild, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onNavigateUpFromChild
- `android.app.Activity.onPostCreate()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onPostCreate, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onPostCreate
- `android.app.Activity.onPrepareNavigateUpTaskStack()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onPrepareNavigateUpTaskStack, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onPrepareNavigateUpTaskStack
- `android.app.Activity.onProvideAssistContent()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onProvideAssistContent, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onProvideAssistContent
- `android.app.Activity.onProvideAssistData()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onProvideAssistData, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onProvideAssistData
- `android.app.Activity.onProvideKeyboardShortcuts()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onProvideKeyboardShortcuts, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onProvideKeyboardShortcuts
- `android.app.Activity.onProvideReferrer()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onProvideReferrer, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onProvideReferrer
- `android.app.Activity.onRestoreInstanceState()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onRestoreInstanceState, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onRestoreInstanceState
- `android.app.Activity.onSaveInstanceState()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onSaveInstanceState, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onSaveInstanceState
- `android.app.Activity.onStateNotSaved()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.onStateNotSaved, com.volcengine.zeus.activity.GenerateProxyActivity.onStateNotSaved
- `android.app.Activity.onVisibleBehindCanceled()` from com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.onVisibleBehindCanceled, com.volcengine.zeus.activity.GenerateProxyActivity.onVisibleBehindCanceled
- `android.app.Activity.releaseInstance()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.releaseInstance, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.releaseInstance
- `android.app.Activity.requestDragAndDropPermissions()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.requestDragAndDropPermissions, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.requestDragAndDropPermissions
- `android.app.Activity.requestVisibleBehind()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.requestVisibleBehind, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.requestVisibleBehind
- `android.app.Activity.setContentTransitionManager()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.setContentTransitionManager, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.setContentTransitionManager
- `android.app.Activity.setEnterSharedElementCallback()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.setEnterSharedElementCallback, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.setEnterSharedElementCallback
- `android.app.Activity.setExitSharedElementCallback()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.setExitSharedElementCallback, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.setExitSharedElementCallback
- `android.app.Activity.setInheritShowWhenLocked()` from com.volcengine.zeus.wrapper.GenerateActivityWrapper.setInheritShowWhenLocked, com.volcengine.zeus.wrapper.GenerateFragmentActivityWrapper.setInheritShowWhenLocked
- ... and 260 more (all in gaps.json)

## Android classes the runtime lacks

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
- android.view.WindowInsetsAnimationController (11)
- android.accessibilityservice.AccessibilityService (9)
- android.accessibilityservice.AccessibilityServiceInfo (9)
- android.location.GpsSatellite (9)
- android.service.media.MediaBrowserService (9)
- android.view.FrameMetrics (9)
- android.media.ExifInterface (8)
- android.net.UrlQuerySanitizer (8)
- android.app.AppComponentFactory (7)
- android.media.MediaDrm$KeyRequest (7)
- android.telephony.cdma.CdmaCellLocation (7)
- android.widget.Gallery (7)
- android.app.SharedElementCallback (6)
- android.graphics.Movie (6)
- android.media.MediaParser$SeekMap (6)
- android.media.browse.MediaBrowser$MediaItem (6)
- android.net.SSLSessionCache (6)
- android.net.wifi.p2p.WifiP2pDevice (6)
- ... and 74 more (all in gaps.json)

## Java parts missing on iPhone

- backport  org/threeten/bp/ (java.time: the ThreeTen backport, BSD licence)
- NO HELPER  java/lang/Process.waitFor(JLjava/util/concurrent/TimeUnit;)Z  x1
- NO HELPER  java/lang/invoke/MethodHandle.bindTo(Ljava/lang/Object;)Ljava/lang/invoke/MethodHandle;  x1
- NO HELPER  java/lang/invoke/MethodHandle.invokeWithArguments([Ljava/lang/Object;)Ljava/lang/Object;  x1
- NO HELPER  java/lang/invoke/MethodHandles$Lookup.unreflectSpecial(Ljava/lang/reflect/Method;Ljava/lang/Class;)Ljava/lang/invoke/MethodHandle;  x1
- NO HELPER  java/lang/invoke/MethodHandles.lookup()Ljava/lang/invoke/MethodHandles$Lookup;  x1
- NO HELPER  java/util/zip/ZipInputStream.<init>(Ljava/io/InputStream;Ljava/nio/charset/Charset;)V  x2
- NO HELPER  javax/net/ssl/SSLParameters.setEndpointIdentificationAlgorithm(Ljava/lang/String;)V  x2
- NO HELPER  javax/net/ssl/SSLSocket.getHandshakeApplicationProtocol()Ljava/lang/String;  x1
- NO HELPER  javax/net/ssl/SSLSocket.getHandshakeApplicationProtocolSelector()Llab/j8/function/BiFunction;  x1
- NO HELPER  javax/net/ssl/SSLSocket.setHandshakeApplicationProtocolSelector(Llab/j8/function/BiFunction;)V  x1
- class not in rt  java/lang/instrument/Instrumentation  x1
- class not in rt  javax/annotation/MatchesPattern  x2
- class not in rt  javax/annotation/MatchesPattern$a  x1
- class not in rt  javax/annotation/Nonnegative$a  x1
- class not in rt  javax/annotation/Nonnull$a  x1
- class not in rt  javax/annotation/RegEx$a  x1
- class not in rt  javax/annotation/meta/When  x4
- class not in rt  javax/microedition/khronos/egl/EGL10  x82
- class not in rt  javax/microedition/khronos/egl/EGLContext  x8
- class not in rt  javax/microedition/khronos/opengles/GL10  x2

## Native libraries

- `libEncryptor.so`
- `libEncryptorP.so`
- `libFlowReporter.so`
- `libImgoFfmpeg4.so`
- `libImgoHelp.so`
- `libImgoMediaPlayer_5.5.3.so`
- `libImgoexs.so`
- `libMMASignature.so`
- `libMZSignature.so`
- `libPglmetasec_ml.so`
- `libPlatformJNI.so`
- `libads-ac.so`
- `libads-c.so`
- `libadsdkJni.so`
- `libapminsighta.so`
- `libapminsightb.so`
- `libavmdl_lite.so`
- `libbcapJNI.so`
- `libbootupdateid-lib.so`
- `libbreakpad-core.so`
- `libbsdiffutils.so`
- `libc++_shared.so`
- `libcrypto.1.1.so`
- `libed25519.so`
- `libffmpeg.so`
- `libffmpegJNI.so`
- `libfsp2p.so`
- `libgav1JNI.so`
- `libglide-webp.so`
- `libhm_android_danmaku.so`
- `libhm_android_player.so`
- `libmarsxlog.so`
- `libmgtvp2p.so`
- `libmmkv.so`
- `libomas-wbkit.so`
- `libopluslog.so`
- `libpangleflipped.so`
- `libprivate-constants-v3.so`
- `librtmp-jni.so`
- `libskia.so`
- ... and 11 more (all in gaps.json)

```
libEncryptor.so: code 67 KB, data 4 KB, 29 pointers, 8 exports, ADRP re-aimed 20, canary loads 0, thread pointer stubs 9, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 241 instructions moved to stubs that keep it per thread
libEncryptorP.so: code 67 KB, data 4 KB, 29 pointers, 8 exports, ADRP re-aimed 20, canary loads 0, thread pointer stubs 9, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 241 instructions moved to stubs that keep it per thread
libFlowReporter.so: code 1316 KB, data 52 KB, 4622 pointers, 3118 exports, ADRP re-aimed 3727, canary loads 0, thread pointer stubs 751, unwind table fixes 8
  note: x18 (cleared by Apple's kernel): 35 instructions moved to stubs that keep it per thread
libcrypto.1.1.so: code 1138 KB, data 94 KB, 5632 pointers, 2949 exports, ADRP re-aimed 1775, canary loads 0, thread pointer stubs 0, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 544 instructions moved to stubs that keep it per thread
libssl.1.1.so: code 351 KB, data 37 KB, 1737 pointers, 442 exports, ADRP re-aimed 819, canary loads 0, thread pointer stubs 0, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 9 instructions moved to stubs that keep it per thread
libImgoFfmpeg4.so: code 3400 KB, data 3515 KB, 6219 pointers, 2387 exports, ADRP re-aimed 3346, canary loads 0, thread pointer stubs 0, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 8533 instructions moved to stubs that keep it per thread
libImgoHelp.so: code 5 KB, data 6 KB, 31 pointers, 15 exports, ADRP re-aimed 34, canary loads 0, thread pointer stubs 0, unwind table fixes 0
libImgoexs.so: code 18 KB, data 4 KB, 12 pointers, 64 exports, ADRP re-aimed 41, canary loads 0, thread pointer stubs 0, unwind table fixes 0
libImgoMediaPlayer_5.5.3.so: code 1225 KB, data 56 KB, 1955 pointers, 1387 exports, ADRP re-aimed 2148, canary loads 0, thread pointer stubs 0, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 651 instructions moved to stubs that keep it per thread
libMMASignature.so: code 11 KB, data 4 KB, 22 pointers, 25 exports, ADRP re-aimed 26, canary loads 0, thread pointer stubs 0, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 53 instructions moved to stubs that keep it per thread
libMZSignature.so: code 11 KB, data 4 KB, 26 pointers, 26 exports, ADRP re-aimed 29, canary loads 0, thread pointer stubs 0, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 53 instructions moved to stubs that keep it per thread
libPglmetasec_ml.so: code 1121 KB, data 136 KB, 3094 pointers, 70 exports, ADRP re-aimed 1703, canary loads 0, thread pointer stubs 804, unwind table fixes 2
  note: x18 (cleared by Apple's kernel): 846 instructions moved to stubs that keep it per thread; 7 left as they were (SVE/SME, never run on Apple chips); 2 left as they were (it moves the stack pointer)
  note: 86 raw system calls (svc): Linux system calls do not exist on iOS
libPlatformJNI.so: code 1 KB, data 4 KB, 5 pointers, 8 exports, ADRP re-aimed 5, canary loads 0, thread pointer stubs 0, unwind table fixes 0
libads-ac.so: code 3 KB, data 4 KB, 11 pointers, 11 exports, ADRP re-aimed 11, canary loads 0, thread pointer stubs 4, unwind table fixes 0
libads-c.so: code 7 KB, data 4 KB, 12 pointers, 20 exports, ADRP re-aimed 79, canary loads 0, thread pointer stubs 4, unwind table fixes 0
libadsdkJni.so: code 5 KB, data 4 KB, 14 pointers, 13 exports, ADRP re-aimed 16, canary loads 0, thread pointer stubs 4, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 12 instructions moved to stubs that keep it per thread
libapminsighta.so: code 94 KB, data 16 KB, 262 pointers, 36 exports, ADRP re-aimed 346, canary loads 0, thread pointer stubs 66, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 30 instructions moved to stubs that keep it per thread
```

## Send this back

Copy everything in the box and send it to Claude to get these parts into the translator.

```text
APK2IPA missing-parts feedback v1
app: Videos | package com.heytap.yoli | version 40.6.4.1 | sdk 22-32
converter: eb1626cbfd | 2026-12-30 14:08 UTC | https://github.com/liuliu13/apk-to-ipa-lab/actions/runs/52765562554
summary: 1 Android part called but not translated; 6 errors caught; 51 native libraries; 99.4% of Android uses covered
verdict: Stopped by: native code (mmkv) that the Linux test run can't load. Fixable: yes on iPhone where the native-code translation covers that library.
called-missing:
  android.webkit.WebView.setDataDirectorySuffix() x2
errors:
  Application.onCreate: java.lang.UnsatisfiedLinkError: no mmkv in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib x3
  start com.heytap.yoli.splash.SplashActivity: java.lang.RuntimeException: can't create activity com.heytap.yoli.splash.SplashActivity x3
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
  android.media.MediaDrm (56)
  android.renderscript.Allocation (46)
  android.media.MediaParser (41)
  android.renderscript.ScriptIntrinsicBlur (39)
  android.app.ActivityManager$ProcessErrorStateInfo (33)
  android.net.Proxy (31)
  android.renderscript.RenderScript (26)
  android.webkit.SslErrorHandler (25)
  android.widget.AdapterViewFlipper (23)
  android.net.LocalSocket (21)
  android.inputmethodservice.Keyboard$Key (20)
  android.media.RemoteControlClient$MetadataEditor (18)
  dalvik.system.DexFile (17)
  android.app.Presentation (16)
  android.location.GnssStatus (15)
  android.net.http.SslError (15)
  android.net.LocalServerSocket (14)
  android.security.KeyPairGeneratorSpec$Builder (14)
  android.media.RemoteControlClient (13)
  android.media.browse.MediaBrowser (13)
  android.inputmethodservice.KeyboardView (11)
  android.renderscript.Element (11)
  android.view.WindowInsetsAnimationController (11)
  android.accessibilityservice.AccessibilityService (9)
  android.accessibilityservice.AccessibilityServiceInfo (9)
  android.location.GpsSatellite (9)
  android.service.media.MediaBrowserService (9)
  android.view.FrameMetrics (9)
  android.media.ExifInterface (8)
  android.net.UrlQuerySanitizer (8)
  ... and 84 more
java:
  backport  org/threeten/bp/ (java.time: the ThreeTen backport, BSD licence)
  NO HELPER  java/lang/Process.waitFor(JLjava/util/concurrent/TimeUnit;)Z  x1
  NO HELPER  java/lang/invoke/MethodHandle.bindTo(Ljava/lang/Object;)Ljava/lang/invoke/MethodHandle;  x1
  NO HELPER  java/lang/invoke/MethodHandle.invokeWithArguments([Ljava/lang/Object;)Ljava/lang/Object;  x1
  NO HELPER  java/lang/invoke/MethodHandles$Lookup.unreflectSpecial(Ljava/lang/reflect/Method;Ljava/lang/Class;)Ljava/lang/invoke/MethodHandle;  x1
  NO HELPER  java/lang/invoke/MethodHandles.lookup()Ljava/lang/invoke/MethodHandles$Lookup;  x1
  NO HELPER  java/util/zip/ZipInputStream.<init>(Ljava/io/InputStream;Ljava/nio/charset/Charset;)V  x2
  NO HELPER  javax/net/ssl/SSLParameters.setEndpointIdentificationAlgorithm(Ljava/lang/String;)V  x2
  NO HELPER  javax/net/ssl/SSLSocket.getHandshakeApplicationProtocol()Ljava/lang/String;  x1
  NO HELPER  javax/net/ssl/SSLSocket.getHandshakeApplicationProtocolSelector()Llab/j8/function/BiFunction;  x1
  NO HELPER  javax/net/ssl/SSLSocket.setHandshakeApplicationProtocolSelector(Llab/j8/function/BiFunction;)V  x1
  class not in rt  java/lang/instrument/Instrumentation  x1
  class not in rt  javax/annotation/MatchesPattern  x2
  class not in rt  javax/annotation/MatchesPattern$a  x1
  class not in rt  javax/annotation/Nonnegative$a  x1
  class not in rt  javax/annotation/Nonnull$a  x1
  class not in rt  javax/annotation/RegEx$a  x1
  class not in rt  javax/annotation/meta/When  x4
  class not in rt  javax/microedition/khronos/egl/EGL10  x82
  class not in rt  javax/microedition/khronos/egl/EGLContext  x8
  class not in rt  javax/microedition/khronos/opengles/GL10  x2
native:
  libEncryptor.so
  libEncryptorP.so
  libFlowReporter.so
  libImgoFfmpeg4.so
  libImgoHelp.so
  libImgoMediaPlayer_5.5.3.so
  libImgoexs.so
  libMMASignature.so
  libMZSignature.so
  libPglmetasec_ml.so
  libPlatformJNI.so
  libads-ac.so
  libads-c.so
  libadsdkJni.so
  libapminsighta.so
  libapminsightb.so
  libavmdl_lite.so
  libbcapJNI.so
  libbootupdateid-lib.so
  libbreakpad-core.so
  libbsdiffutils.so
  libc++_shared.so
  libcrypto.1.1.so
  libed25519.so
  libffmpeg.so
  ... and 26 more
end
```

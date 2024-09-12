## Setup
* Download Matching Platform
  * https://gstreamer.freedesktop.org/download/#Android
  * v21 Lollipop for `v1.22.7`
* Edit settings
```diff
gstreamer_samples/android (main)$ git diff ./gradle.properties
diff --git a/android/gradle.properties b/android/gradle.properties
index 846354f..af23d7d 100644
--- a/android/gradle.properties
+++ b/android/gradle.properties
@@ -1,4 +1,4 @@
 # references
 # - https://tomgregory.com/gradle-project-properties-best-practices/
 #
-gstAndroidRoot=
+gstAndroidRoot=/home/rofox/work2/gst-android-1.22.7

```
```diff
gstreamer_samples/android (main)$ git diff ./local.properties
diff --git a/android/local.properties b/android/local.properties
index bf3d326..d6beec7 100644
--- a/android/local.properties
+++ b/android/local.properties
@@ -4,6 +4,6 @@
 # Location of the SDK. This is only used by Gradle.
 # For customization when using a Version Control System, please read the
 # header note.
-#Wed Aug 17 19:45:46 KST 2022
-ndk.dir=
-sdk.dir=
+#Tue Nov 28 17:09:13 KST 2023
+sdk.dir=/home/rofox/Android/Sdk
+ndk.dir=/home/rofox/Android/Sdk/ndk/21.4.7075529
```
```diff
gstreamer_samples/android (main)$ git diff ./stereo-video-udp/build.gradle
diff --git a/android/stereo-video-udp/build.gradle b/android/stereo-video-udp/build.gradle
index 8ca417e..73ec662 100644
--- a/android/stereo-video-udp/build.gradle
+++ b/android/stereo-video-udp/build.gradle
@@ -6,8 +6,8 @@ android {
 
     defaultConfig {
         applicationId "org.freedesktop.gstreamer.examples.stereo_video_viewer_udp"
-        minSdkVersion 15
-        targetSdkVersion 15
+        minSdkVersion 21
+        targetSdkVersion 21
         versionCode 1
         versionName "1.0"
```
## Video Sender from Desktop

```diff
diff --git a/remote/udp_streaming_stereo_jpeg_sender.sh b/remote/udp_streaming_stereo_jpeg_sender.sh
index 1791956..21268ef 100644
--- a/remote/udp_streaming_stereo_jpeg_sender.sh
+++ b/remote/udp_streaming_stereo_jpeg_sender.sh
@@ -3,7 +3,7 @@
 set -x
 
 #HOST=54.193.231.0 # US server
-HOST=127.0.0.1
+HOST=192.168.55.231
 PORT0=5000
 PORT1=5001
```
```
remote (main)$ sh ./udp_streaming_stereo_jpeg_sender.sh
```
## Trouble Shooting
* mismatching minSdkVersion
  * https://discuss.cocos2d-x.org/t/ccconsole-cpp-738-error-undefined-reference-to-rand/25298/5
```
gstreamer_samples/android (main)$ ./gradlew :stereo-video-udp:externalNativeBuildDebug

> Task :stereo-video-udp:externalNativeBuildDebug
Build stereo-video-viewer-udp arm64-v8a
[arm64-v8a] Compile++      : stereo-video-viewer-udp <= stereo-video-viewer-udp.cpp
[arm64-v8a] Compile++      : stereo-video-viewer-udp <= dummy.cpp
GStreamer      : [GEN] => gst-android-build/arm64-v8a/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/arm64-v8a/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/arm64-v8a/libgstreamer_android.so
Done mkdir
Done cp
[arm64-v8a] SharedLibrary  : libstereo-video-viewer-udp.so
Build stereo-video-viewer-udp armeabi-v7a
[armeabi-v7a] Compile++ thumb: stereo-video-viewer-udp <= stereo-video-viewer-udp.cpp
[armeabi-v7a] Compile++ thumb: stereo-video-viewer-udp <= dummy.cpp
GStreamer      : [GEN] => gst-android-build/armeabi-v7a/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/armeabi-v7a/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/armeabi-v7a/libgstreamer_android.so
/home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/webrtc-audio-processing-0.2/_builddir/../webrtc/modules/audio_processing/intelligibility/intelligibility_utils.cc:36: error: undefined reference to 'rand'
/home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/srt-1.4.3/srtcore/api.cpp:204: error: undefined reference to 'srand'
/home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/srt-1.4.3/srtcore/api.cpp:206: error: undefined reference to 'rand'
/home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/srt-1.4.3/srtcore/core.h:403: error: undefined reference to 'srand'
/home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/srt-1.4.3/srtcore/core.h:404: error: undefined reference to 'rand'
/home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/srt-1.4.3/srtcore/congctl.cpp:529: error: undefined reference to 'srand'

...

  /home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/glib-2.74.4/_builddir/../glib/gstrfuncs.c:1267: error: undefined reference to 'strtoll_l'
  /home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/glib-2.74.4/_builddir/../glib/gutils.c:3170: error: undefined reference to 'getauxval'
  /home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/glib-2.74.4/_builddir/../glib/gspawn.c:2535: error: undefined reference to 'signal'
  /home/nirbheek/projects/repos/cerbero.git/1.22/build/sources/android_universal/armv7/glib-2.74.4/_builddir/../glib/gnulib/vasnprintf.c:1691: error: undefined reference to '__ctype_get_mb_cur_max'
  clang++: error: linker command failed with exit code 1 (use -v to see invocation)
  make: *** [/home/rofox/work2/gst-android-1.22.7/armv7/share/gst-android/ndk-build//gstreamer-1.0.mk:234: buildsharedlibrary_armeabi-v7a] Error 1


* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.

* Get more help at https://help.gradle.org

BUILD FAILED in 9s
3 actionable tasks: 1 executed, 2 up-to-date

```
## Build With Command Line
```
gstreamer_samples/android (main)$ ./gradlew :stereo-video-udp:externalNativeBuildDebug

> Configure project :
task clean defined
subproject name = android-tutorial-5
subproject name = stereo-video-udp

> Configure project :stereo-video-udp
stereo-video-udp:cleanWorkAround() defined

> Task :stereo-video-udp:externalNativeBuildDebug
Build stereo-video-viewer-udp arm64-v8a
[arm64-v8a] Compile++      : stereo-video-viewer-udp <= stereo-video-viewer-udp.cpp
[arm64-v8a] Compile++      : stereo-video-viewer-udp <= dummy.cpp
GStreamer      : [GEN] => gst-android-build/arm64-v8a/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/arm64-v8a/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/arm64-v8a/libgstreamer_android.so
Done mkdir
Done cp
[arm64-v8a] Prebuilt       : libgstreamer_android.so <= gst-android-build/arm64-v8a/
[arm64-v8a] Prebuilt       : libc++_shared.so <= <NDK>/sources/cxx-stl/llvm-libc++/libs/arm64-v8a/
[arm64-v8a] SharedLibrary  : libstereo-video-viewer-udp.so
Build stereo-video-viewer-udp armeabi-v7a
[armeabi-v7a] Compile++ thumb: stereo-video-viewer-udp <= stereo-video-viewer-udp.cpp
[armeabi-v7a] Compile++ thumb: stereo-video-viewer-udp <= dummy.cpp
GStreamer      : [GEN] => gst-android-build/armeabi-v7a/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/armeabi-v7a/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/armeabi-v7a/libgstreamer_android.so
Done mkdir
Done cp
[armeabi-v7a] Prebuilt       : libgstreamer_android.so <= gst-android-build/armeabi-v7a/
[armeabi-v7a] Prebuilt       : libc++_shared.so <= <NDK>/sources/cxx-stl/llvm-libc++/libs/armeabi-v7a/
[armeabi-v7a] SharedLibrary  : libstereo-video-viewer-udp.so
Build stereo-video-viewer-udp x86
[x86] Compile++      : stereo-video-viewer-udp <= stereo-video-viewer-udp.cpp
[x86] Compile++      : stereo-video-viewer-udp <= dummy.cpp
GStreamer      : [GEN] => gst-android-build/x86/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/x86/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/x86/libgstreamer_android.so
Done mkdir
Done cp
[x86] Prebuilt       : libgstreamer_android.so <= gst-android-build/x86/
[x86] Prebuilt       : libc++_shared.so <= <NDK>/sources/cxx-stl/llvm-libc++/libs/x86/
[x86] SharedLibrary  : libstereo-video-viewer-udp.so
Build stereo-video-viewer-udp x86_64
[x86_64] Compile++      : stereo-video-viewer-udp <= stereo-video-viewer-udp.cpp
[x86_64] Compile++      : stereo-video-viewer-udp <= dummy.cpp
GStreamer      : [GEN] => gst-android-build/x86_64/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/x86_64/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/x86_64/libgstreamer_android.so
Done mkdir
Done cp
[x86_64] Prebuilt       : libgstreamer_android.so <= gst-android-build/x86_64/
[x86_64] Prebuilt       : libc++_shared.so <= <NDK>/sources/cxx-stl/llvm-libc++/libs/x86_64/
[x86_64] SharedLibrary  : libstereo-video-viewer-udp.so

BUILD SUCCESSFUL in 19s
3 actionable tasks: 2 executed, 1 up-to-date
```
```
gstreamer_samples/android (main)$ ./gradlew :stereo-video-udp:installDebug

> Configure project :
task clean defined
subproject name = android-tutorial-5
subproject name = stereo-video-udp

> Configure project :stereo-video-udp
stereo-video-udp:cleanWorkAround() defined

> Task :stereo-video-udp:externalNativeBuildDebug
Build stereo-video-viewer-udp arm64-v8a
GStreamer      : [GEN] => gst-android-build/arm64-v8a/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/arm64-v8a/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/arm64-v8a/libgstreamer_android.so
Done mkdir
Done cp
Build stereo-video-viewer-udp armeabi-v7a
GStreamer      : [GEN] => gst-android-build/armeabi-v7a/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/armeabi-v7a/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/armeabi-v7a/libgstreamer_android.so
Done mkdir
Done cp
Build stereo-video-viewer-udp x86
GStreamer      : [GEN] => gst-android-build/x86/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/x86/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/x86/libgstreamer_android.so
Done mkdir
Done cp
Build stereo-video-viewer-udp x86_64
GStreamer      : [GEN] => gst-android-build/x86_64/gstreamer_android.c
GStreamer      : [COMPILE] => gst-android-build/x86_64/gstreamer_android.c
GStreamer      : [LINK] => gst-android-build/x86_64/libgstreamer_android.so
Done mkdir
Done cp

> Task :stereo-video-udp:installDebug
Installing APK 'stereo-video-udp-debug.apk' on 'Quest 2 - 12' for stereo-video-udp:debug
Installing APK 'stereo-video-udp-debug.apk' on 'Pixel 7 - 13' for stereo-video-udp:debug
Installed on 2 devices.

BUILD SUCCESSFUL in 27s
31 actionable tasks: 2 executed, 29 up-to-date
```
```
gstreamer_samples/android (main)$ ./gradlew :stereo-video-udp:cleanAll

> Configure project :
task clean defined
subproject name = android-tutorial-5
subproject name = stereo-video-udp

> Configure project :stereo-video-udp
stereo-video-udp:cleanWorkAround() defined

> Task :stereo-video-udp:externalNativeBuildCleanDebug
Clean gstreamer_android armeabi-v7a,stereo-video-viewer-udp armeabi-v7a
[armeabi-v7a] Clean          : android_support [armeabi-v7a]
[armeabi-v7a] Clean          : c++_shared [armeabi-v7a]
[armeabi-v7a] Clean          : c++_static [armeabi-v7a]
[armeabi-v7a] Clean          : c++abi [armeabi-v7a]
[armeabi-v7a] Clean          : gstreamer_android [armeabi-v7a]
[armeabi-v7a] Clean          : stereo-video-viewer-udp [armeabi-v7a]
[armeabi-v7a] Clean          : unwind [armeabi-v7a]
Clean gstreamer_android arm64-v8a,stereo-video-viewer-udp arm64-v8a
[arm64-v8a] Clean          : c++_shared [arm64-v8a]
[arm64-v8a] Clean          : c++_static [arm64-v8a]
[arm64-v8a] Clean          : c++abi [arm64-v8a]
[arm64-v8a] Clean          : gstreamer_android [arm64-v8a]
[arm64-v8a] Clean          : stereo-video-viewer-udp [arm64-v8a]
Clean gstreamer_android x86,stereo-video-viewer-udp x86
[x86] Clean          : android_support [x86]
[x86] Clean          : c++_shared [x86]
[x86] Clean          : c++_static [x86]
[x86] Clean          : c++abi [x86]
[x86] Clean          : gstreamer_android [x86]
[x86] Clean          : stereo-video-viewer-udp [x86]
Clean gstreamer_android x86_64,stereo-video-viewer-udp x86_64
[x86_64] Clean          : c++_shared [x86_64]
[x86_64] Clean          : c++_static [x86_64]
[x86_64] Clean          : c++abi [x86_64]
[x86_64] Clean          : gstreamer_android [x86_64]
[x86_64] Clean          : stereo-video-viewer-udp [x86_64]

> Task :stereo-video-udp:externalNativeBuildCleanRelease
Clean gstreamer_android armeabi-v7a,stereo-video-viewer-udp armeabi-v7a
[armeabi-v7a] Clean          : android_support [armeabi-v7a]
[armeabi-v7a] Clean          : c++_shared [armeabi-v7a]
[armeabi-v7a] Clean          : c++_static [armeabi-v7a]
[armeabi-v7a] Clean          : c++abi [armeabi-v7a]
[armeabi-v7a] Clean          : gstreamer_android [armeabi-v7a]
[armeabi-v7a] Clean          : stereo-video-viewer-udp [armeabi-v7a]
[armeabi-v7a] Clean          : unwind [armeabi-v7a]
Clean gstreamer_android arm64-v8a,stereo-video-viewer-udp arm64-v8a
[arm64-v8a] Clean          : c++_shared [arm64-v8a]
[arm64-v8a] Clean          : c++_static [arm64-v8a]
[arm64-v8a] Clean          : c++abi [arm64-v8a]
[arm64-v8a] Clean          : gstreamer_android [arm64-v8a]
[arm64-v8a] Clean          : stereo-video-viewer-udp [arm64-v8a]
Clean gstreamer_android x86,stereo-video-viewer-udp x86
[x86] Clean          : android_support [x86]
[x86] Clean          : c++_shared [x86]
[x86] Clean          : c++_static [x86]
[x86] Clean          : c++abi [x86]
[x86] Clean          : gstreamer_android [x86]
[x86] Clean          : stereo-video-viewer-udp [x86]
Clean gstreamer_android x86_64,stereo-video-viewer-udp x86_64
[x86_64] Clean          : c++_shared [x86_64]
[x86_64] Clean          : c++_static [x86_64]
[x86_64] Clean          : c++abi [x86_64]
[x86_64] Clean          : gstreamer_android [x86_64]
[x86_64] Clean          : stereo-video-viewer-udp [x86_64]

> Task :stereo-video-udp:cleanAll
stereo-video-udp:cleanAll doLast() completed

BUILD SUCCESSFUL in 20s
4 actionable tasks: 4 executed
```
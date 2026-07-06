# libvlcjni/libvlc — LibVLC Android JNI Bridge

This module is the Android-facing library that wraps the native VLC engine.
It is published as `org.videolan.android:libvlc-all` on Maven and pulled into
the app at build time. It is only compiled locally when using the `dev` build type.

## Role in the project

```
Android App (Kotlin/Java)
        │
        │  import org.videolan.libvlc.*
        ▼
  libvlcjni/libvlc          ← this module
  ┌──────────────────────────────────────────┐
  │  Java API (src/)                         │
  │    LibVLC, MediaPlayer, Media, ...       │
  │              │  native method calls      │
  │              ▼                           │
  │  JNI glue (jni/)                         │
  │    libvlcjni.c, libvlcjni-mediaplayer.c  │
  │              │  libvlc C API calls       │
  │              ▼                           │
  └──────── libvlcjni/vlc ───────────────────┘
               (the VLC C engine)
```

## Directory structure

```
libvlc/
├── build.gradle          — Android library build config
├── jni/                  — C JNI glue code (compiled into libvlcjni.so)
│   ├── libvlcjni.c               — JNI_OnLoad, JavaVM setup, field caching
│   ├── libvlcjni-vlcobject.c/h   — Base object lifecycle & event dispatch
│   ├── libvlcjni-mediaplayer.c   — MediaPlayer JNI methods
│   ├── libvlcjni-media.c         — Media JNI methods
│   ├── libvlcjni-medialist.c     — MediaList JNI methods
│   ├── libvlcjni-mediadiscoverer.c
│   ├── libvlcjni-rendererdiscoverer.c
│   ├── libvlcjni-dialog.c
│   ├── utils.h                   — Shared JNI helper macros
│   ├── log.h / std_logger.c      — Android logcat bridge
│   └── Android.mk                — NDK build rules
└── src/org/videolan/libvlc/
    ├── LibVLC.java           — Engine instance; must be created first
    ├── MediaPlayer.java      — Playback control (play/pause/seek/rate)
    ├── Media.java            — Media item (URI + options + tracks)
    ├── MediaList.java        — Ordered list of Media items
    ├── MediaDiscoverer.java  — Network/local media discovery
    ├── RendererDiscoverer.java / RendererItem.java — Chromecast etc.
    ├── AWindow.java          — Android Surface lifecycle manager
    ├── VLCObject.java        — Base class for all JNI-backed objects
    ├── Dialog.java           — VLC dialog callbacks to Java
    ├── VideoHelper.java      — Surface attach/detach helpers
    ├── interfaces/           — Public callback interfaces
    ├── media/
    │   └── MediaPlayer.java  — Unused android.media.MediaPlayer shim
    ├── stubs/                — Test stubs (no native dependency)
    └── util/                 — VLCUtil, Strings helpers
```

## Key concepts

### VLCObject — the base of all JNI objects

Every object that wraps a native C struct extends `VLCObject`:

```
VLCObject
├── LibVLC         → libvlc_instance_t*
├── MediaPlayer    → libvlc_media_player_t*
├── Media          → libvlc_media_t*
├── MediaList      → libvlc_media_list_t*
└── MediaDiscoverer→ libvlc_media_discoverer_t*
```

The C pointer is stored as a `long mInstance` field on the Java object.
- **Write pointer**: `VLCJniObject_setInstance()` → `SetLongField(mInstance, ptr)`
- **Read pointer**: `VLCJniObject_getInstance()` → `GetLongField(mInstance)` cast via `(intptr_t)`

### vlcjni_object — the C-side counterpart

```c
struct vlcjni_object {
    libvlc_instance_t *p_libvlc;   // parent engine (NULL for LibVLC itself)
    union {
        libvlc_instance_t  *p_libvlc;
        libvlc_media_t     *p_m;
        libvlc_media_player_t *p_mp;
        // ...
    } u;                           // the actual native object
    vlcjni_object_owner *p_owner;  // event dispatch state
    vlcjni_object_sys   *p_sys;    // object-specific private data
};
```

### Creation order — LibVLC must come first

```java
// Correct
LibVLC libvlc = new LibVLC(context, options);
MediaPlayer mp  = new MediaPlayer(libvlc);

// Wrong — MediaPlayer cannot exist without LibVLC
// because libvlc_media_player_new() requires libvlc_instance_t*
```

### Event dispatch pipeline

Native VLC events travel to Java via:

```
libvlc C event → libvlc_event_manager callback
    → VLCJniObject_eventCallback() (jni/libvlcjni-vlcobject.c)
    → jni_get_env() → AttachCurrentThread if needed
    → CallVoidMethod(dispatchEventFromNativeID, type, arg1, arg2)
    → VLCObject.dispatchEventFromNative() (Java)
    → mHandler.post()
    → registered listener.onEvent()
```

### AWindow — Android Surface management

`MediaPlayer.java` owns an `AWindow` instance (`mWindow`) which manages
the two Android surfaces VLC renders onto:

```
AWindow.SurfaceCallback
├── onSurfacesCreated()  → calls play() or setVideoTrackEnabled(true)
└── onSurfacesDestroyed()→ calls setVideoTrackEnabled(false)
```

The `AWindow` is passed to native via `libvlc_media_player_set_android_context()`.

## JNI file responsibilities

| File | Responsibility |
|------|---------------|
| `libvlcjni.c` | `JNI_OnLoad`: caches Java field/method IDs into `struct fields` |
| `libvlcjni-vlcobject.c` | Object lifecycle, event attach/dispatch, pointer storage |
| `libvlcjni-mediaplayer.c` | play/pause/seek/setMedia/getTime JNI methods |
| `libvlcjni-media.c` | URI parsing, track info, slave/subtitle add |
| `libvlcjni-medialist.c` | list insert/remove/count |
| `libvlcjni-dialog.c` | VLC dialog (login/progress/error) callbacks |

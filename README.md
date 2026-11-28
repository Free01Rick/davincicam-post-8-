[README-PORT.md](https://github.com/user-attachments/files/35535712/README-PORT.md)
# DaVinci-Cam v12 — iPhone SE 2020 (A13) / iOS 18.4 / Dopamine 3 port

Source port of the v11.2 rootless tweak. The target is `iPhone12,8` (iPhone SE
2020, A13, arm64e), iOS 18.4, Dopamine 3.0+ (rootless, ElleKit). Dopamine 3.0's
published table lists A12/A13 on iOS 16.6–18.7.1 and iOS 26.0–26.0.1, so an A13
SE on 18.4 is in scope for the jailbreak itself.

For a non-developer recipient, send `INSTRUCTIONS.txt` with this folder. The
one-command paths are `build-macos.sh` (Mac/Xcode) and `build-on-device.sh`
(jailbroken phone with Theos). GitHub Actions is in `.github/workflows/`.

## Why the attached build cannot work on the SE

The attached `com.davinci.cam_11.2-2-1+debug_iphoneos-arm64.deb` is not a valid
Debian package and its dylib is the wrong architecture for an A13 daemon.

Artifact facts (local extraction):

```
deb:  C:\Users\Work\Downloads\Telegram Desktop\com.davinci.cam_11.2-2-1+debug_iphoneos-arm64.deb
7z l: only one member: data.tar.lzma  (no control.tar, no postinst)
dylib: var/jb/Library/MobileSubstrate/DynamicLibraries/DavinciCam.dylib
sha256 F320AAC977703F1DBA29FF9993335C8A50FE7FC08DD7A4A66E7F2F2A4BF894F3
```

Mach-O header of that dylib:

```
cputype=16777228 (0x0100000c = CPU_TYPE_ARM64)
cpusubtype=0x00000000            <-- plain arm64, NOT arm64e
LC_BUILD_VERSION minos=14.0 sdk=16.4
LC_LOAD_DYLIB /usr/lib/libavformat.59.dylib
LC_LOAD_DYLIB /usr/lib/libavcodec.59.dylib
LC_LOAD_DYLIB /usr/lib/libavutil.57.dylib
LC_LOAD_DYLIB /usr/lib/libswresample.4.dylib
```

Two hard blockers:

1. **arm64 cannot inject into arm64e mediaserverd.** Theos documents this:
   <https://theos.dev/docs/arm64e-deployment> — "it is necessary to build for
   this architecture in order to inject code into iOS platform binaries which
   are built using the arm64e architecture. Due to the nature of pointer
   authentication, backwards compatibility with arm64 (armv8.0) binaries is not
   implemented."
   A13 is arm64e; `mediaserverd` is a platform binary. The v12 build therefore
   ships `ARCHS = arm64 arm64e`.
2. **Rootful FFmpeg paths on a rootless device.** The v11 dylib asks dyld for
   `/usr/lib/libav*.dylib`. On rootless Dopamine those files are not there, and
   the Procursus rootless FFmpeg is **thin arm64**, not arm64e. Checked from
   `https://apt.procurs.us/pool/main/iphoneos-arm64-rootless/1800/ffmpeg/`
   (`libavformat59`, `libavcodec59`, `libavutil57`, `libswresample4` 5.1.2):
   every dylib header is `cputype=0x0100000c cpusubtype=0x0` (arm64 only).
   v12 removes the runtime FFmpeg dependency entirely: FFmpeg is built static
   for arm64 and arm64e and linked into the tweak.

The v11 source also had three logic defects that matter on iOS 18:

- `emitSampleBuffer:` was looked up on `BWNode` subclasses, but iOS 18.1's
  `CMCapture.framework` declares it on **`BWNodeOutput`**:
  `-(void)emitSampleBuffer:(opaqueCMSampleBufferRef)arg1 ;`
- `hookAllBWNodes()` ran in `%ctor` and silently gave up if `BWNode` was not
  already loaded. CMCapture/Bose can be loaded lazily.
- Every BWNode subclass was given a method with `class_addMethod`, and the
  original IMP was looked up by `_self` class. That is fragile and can drop
  buffers or recurse when a subclass calls `super`.

## iOS 18.1 CMCapture evidence (closest public headers to 18.4)

From <https://developer.limneos.net/index.php?ios=18.1&framework=CMCapture.framework>:

```
BWCrossoverNode       : BWNode      -(void)renderSampleBuffer:(opaqueCMSampleBufferRef)arg1 forInput:(id)arg2 ;
BWPixelTransferNode   : BWNode      -(void)renderSampleBuffer:(opaqueCMSampleBufferRef)arg1 forInput:(id)arg2 ;
BWRemoteQueueSinkNode : BWSinkNode  -(void)renderSampleBuffer:(opaqueCMSampleBufferRef)arg1 forInput:(id)arg2 ;
BWImageQueueSinkNode  : BWSinkNode  -(void)renderSampleBuffer:(opaqueCMSampleBufferRef)arg1 forInput:(id)arg2 ;
BWNodeOutput          : NSObject    -(void)emitSampleBuffer:(opaqueCMSampleBufferRef)arg1 ;
```

`BWRemoteQueueSinkNode` is the important addition for iOS 16–18: it is the sink
that hands camera frames to a remote client (an app using AVCaptureVideoDataOutput
/ preview). It did not exist in the v11 target set.

## What v12 changes

| Area | v11 | v12 |
|---|---|---|
| Arch | `ARCHS = arm64` | `ARCHS = arm64 arm64e` |
| FFmpeg | dynamic `/usr/lib/libav*.dylib` | static arm64+arm64e `.a`, linked in |
| Hook timing | `%ctor` only | `%ctor` + `_dyld_register_func_for_add_image` + 500 ms poll (120 s) |
| Render hook | every subclass via `class_addMethod` | only owners, pre-scanned original IMPs, super-call guard |
| Emit hook | `BWNode` subclasses (dead) | `BWNodeOutput` + subclasses |
| Targets | Crossover + PixelTransfer | + `BWRemoteQueueSinkNode`, `BWImageQueueSinkNode`; editable via prefs |
| Depth | not checked | depth/disparity + non-video formats rejected |
| Transform | prefs ignored | mirror / rotation / fill / fit / stretch implemented |
| Discovery | render only | render + emit + `/var/tmp/davinci_nodes.txt` |
| Threading | `stop` freed FFmpeg while thread could use it | 3 s join, decode thread owns cleanup |

## Build

### Option A — GitHub Actions (recommended; builds the arm64e slice)

Push this directory to a private repo and run `.github/workflows/build.yml`.
It uses a macOS runner with Xcode, installs Theos, builds the static FFmpeg
archives, then builds `packages/com.davinci.cam_12.0.0_iphoneos-arm64.deb`.

### Option B — macOS with Theos

```sh
chmod +x build-ffmpeg-ios.sh layout/DEBIAN/postinst
export THEOS=$HOME/theos
export PATH="$THEOS/bin:$PATH"
./build-ffmpeg-ios.sh
make clean package FINALPACKAGE=1 ARCHS="arm64 arm64e" TARGET=iphone:clang:latest:15.0
```

### Option C — on-device Theos (SE/8+) — DIAGNOSTIC ONLY

**2026-11-27 finding:** the SE's on-device clang 16/ld64 951.9 produced an
arm64e dylib that iOS 18.4 traps in `libobjc readClass` while mapping it; after
adding a Foundation-preload dylib and converting the player to C, the next
trap is `__NSCFString isEqualToString:` on a static `@"..."` constant. The
on-device linker output is not reliable for these ObjC data/fixups. Use
Option A (GitHub Actions) or Option B (Mac/Xcode) for a usable deb. The
commands below remain useful only to prove the toolchain can emit arm64e.

The 8+ already has Theos at `/var/theos`. **Theos being installed is not enough:
the gate is whether its `ld64` can emit the iOS 14+ new arm64e ABI.** Run the
gate first, from this directory after transferring it:

```sh
scp gate-arm64e-on-8plus.sh root@<8plus-ip>:/var/mobile/
ssh root@<8plus-ip> 'sh /var/mobile/gate-arm64e-on-8plus.sh'
```

PASS means the phone's toolchain produced an arm64e dylib. Then build the port
on the phone:

```sh
cd /var/mobile/davinci-v12
chmod +x build-ffmpeg-ios.sh layout/DEBIAN/postinst
export THEOS=/var/theos
export PATH=/var/theos/bin:/usr/bin:/bin:/usr/sbin:/sbin

ARCHS=arm64e JOBS=2 ./build-ffmpeg-ios.sh
make ARCHS=arm64e clean package FINALPACKAGE=1 \
  TARGET=iphone:clang:latest:15.0
```

`ARCHS=arm64e` builds only the slice the SE needs; `JOBS=2` keeps memory down
on the 8+. If the gate prints FAIL, the on-device `ld64` cannot produce the
new ABI — use Option A. Do not ship an arm64-only dylib for the SE.

The 8+ is rootful; it does not need to install the rootless package. It is a
build host only. The `.deb` is produced under `packages/` and transferred to
the SE.

### Optional: smoke-test the same arm64e dylib on the 8+ (rootful)

The built dylib is path-agnostic (static FFmpeg, `/var/tmp` log). To validate
the arm64e ABI and the hook on iOS 16 before touching the SE, copy it to the
8+'s rootful ElleKit directory and give the daemon a prefs file:

```sh
# on the 8+ after the arm64e build
D=/var/mobile/davinci-v12
cp "$(find $D/.theos -name DavinciCam.dylib | head -1)" /Library/MobileSubstrate/DynamicLibraries/DavinciCam.dylib
cp "$D/DavinciCam.plist" /Library/MobileSubstrate/DynamicLibraries/DavinciCam.plist
ldid -S /Library/MobileSubstrate/DynamicLibraries/DavinciCam.dylib
cat > /var/tmp/davinci_prefs.plist <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
<key>enabled</key><true/>
<key>streamActive</key><true/>
<key>rtmpURL</key><string>rtmp://YOUR_SERVER/live/stream</string>
</dict></plist>
EOF
chmod 666 /var/tmp/davinci_prefs.plist /var/tmp/davinci.log 2>/dev/null || true
killall -9 mediaserverd
tail -f /var/tmp/davinci.log
```

A successful 8+ smoke test prints the arm64e banner, `HOOK: ...`, `[DC] OPEN OK`,
`FIRST FRAME`, and `INJECT ... via ...`. That proves the on-device-built
arm64e slice is accepted by an arm64e mediaserverd. It does not prove iOS 18.4
node names; the SE run still needs the discovery check.

Build sanity checks:

```sh
lipo -info ffmpeg-build/lib/libavformat.a      # arm64 arm64e
lipo -info .theos/obj/debug/DavinciCam.dylib   # arm64 arm64e
otool -L .theos/obj/debug/DavinciCam.dylib | grep -E 'libav|libsw' || echo 'no FFmpeg dylib deps'
```

The second `otool` must print nothing (no `/usr/lib/libav*` lines).

## Install on the SE (Dopamine 3)

```sh
scp packages/com.davinci.cam_12.0.0_iphoneos-arm64.deb root@<se-ip>:/tmp/
ssh root@<se-ip> 'dpkg -i /tmp/com.davinci.cam_12.0.0_iphoneos-arm64.deb; killall -9 mediaserverd'
```

If `dpkg` is not convenient, install the same `.deb` in Sileo/Zebra; the
postinst creates `/var/jb/usr/lib/TweakInject/DavinciCam.dylib` and the
compatibility symlink in `/var/jb/Library/MobileSubstrate/DynamicLibraries`.

Enable in Settings → DaVinci-Cam:

1. Stream URL: `rtmp://<host>/live/<key>`
2. Connect Stream ON
3. Enable Injection ON
4. Open Camera; then check the log.

The preferences domain is `com.davinci.cam`; the daemon reads
`/var/tmp/davinci_prefs.plist` and falls back to
`/var/mobile/Library/Preferences/com.davinci.cam.plist`,
`/var/jb/var/mobile/Library/Preferences/...`, and `CFPreferences`.

## Verify on the SE

```sh
# 1. The dylib must be arm64 + arm64e and free of FFmpeg dylib load commands
lipo -info /var/jb/usr/lib/TweakInject/DavinciCam.dylib
otool -L /var/jb/usr/lib/TweakInject/DavinciCam.dylib | grep -E 'libav|libsw' || echo clean

# 2. mediaserverd must have mapped it
MS=$(pgrep -x mediaserverd | head -1)
vmmap "$MS" | grep -i davinci

# 3. Banner + hook counts
tail -50 /var/tmp/davinci.log
```

Expected first lines:

```
=== DaVinci-Cam v12.0 (rootless) loaded in mediaserverd pid=... arch=arm64e ===
PREFS: inj=1 active=1 discover=0 ... targets=BWCrossoverNode,BWPixelTransferNode,BWRemoteQueueSinkNode,BWImageQueueSinkNode
HOOK: render N/M, emit K/L, classes=... (BWNode subclasses=..., BWNodeOutput subclasses=...)
HOOK: node dump -> /var/tmp/davinci_nodes.txt
[DC] OPEN OK ...
[DC] >>> FIRST FRAME 1920x1080 fmt=... — PLAYING <<<
INJECT: frame#1 ... via BWRemoteQueueSinkNode
```

If the banner is absent, ElleKit did not load the dylib: check `lipo -info`,
the filter plist, and `vmmap`. If the banner is present but `HOOK:` is absent,
CMCapture never loaded in that boot; the poll logs `BWNode not loaded yet` and
keeps trying for 120 s.

## If the default targets miss on iOS 18.4

Turn on **Discovery Mode**, open the target app, and read:

```sh
tail -f /var/tmp/davinci.log
cat /var/tmp/davinci_nodes.txt
```

Look for `SPY: ClassName (outputName) ... [TARGET]` lines carrying the app's
preview/capture resolution. Add the class name to **Extra target nodes**
(comma-separated) or to the `targets` array in
`/var/mobile/Library/Preferences/com.davinci.cam.plist`, then toggle
**Restart mediaserverd**. The node dump lists every BWNode subclass, its
superclass, whether it owns render/emit, and whether it is a target.

## Unknowns / not verified here

- No iPhone SE 2020 was attached to this host. No build artifact was produced
  or installed in this session; the arm64e/FFmpeg build and on-device hook
  counts are pending a macOS/CI build and a `/var/tmp/davinci.log` capture.
- iOS 18.4 headers were not public at the time of writing; the class/method
  evidence is iOS 18.1. The 18.4 minor may rename a node; Discovery Mode is the
  fallback.
- mediaserverd's sandbox on iOS 18.4 may block outbound TCP for the in-daemon
  FFmpeg. If `OPEN FAILED: Operation not permitted` appears, the decode must
  move to a launchd helper with network access; that is not in this port.
- The static FFmpeg build script was syntax-checked, not executed here
  (Windows host, no Xcode). Run the `lipo -info` checks above before install.
- The minimal FFmpeg config enables plain `rtmp://` + `tcp` only. `rtmps://`
  needs a TLS stack that is not linked; use a plain-RTMP ingest or add
  gnutls/securetransport to `build-ffmpeg-ios.sh`.
- Restarting mediaserverd from the Settings UI runs as mobile and may fail on
  iOS 18; run `killall -9 mediaserverd` as root if the switch does nothing.

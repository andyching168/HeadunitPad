# HeadunitPhone — experimental iOS 15 compatibility port

A wireless-only fork of HeadunitPad v0.3.0 (AGPL-3.0; upstream license and attribution retained). It targets the iPhone 7 Plus / iOS 15.8.8 with the Lightning port connected to a separate car audio receiver. No Android USB-host access is required.

## First build
The deployment target is iOS 15.0, the device family includes iPhone, and the iOS 16 MPNowPlayingSession code is replaced by shared MediaPlayer centers. Orientation API availability and compact home controls are addressed. These changes are preliminary; no physical-device test has been run.

Build on the ios15-iphone branch using GitHub Actions. Download the HeadunitPhone-iOS15 artifact, extract the IPA and install with TrollStore. Open the Android Auto developer settings on the Android phone, start the head unit server, join the same Wi-Fi network on the iPhone, and try the direct server or manual IP option. Test while parked.

Acceptance: successful launch on iOS 15.8.8, direct wireless projection, touch, audio played through the Kenwood USB/iPhone source, and diagnostic output. If video or audio fails, copy the app diagnostics. Auto-launch and guaranteed media controls are deferred.

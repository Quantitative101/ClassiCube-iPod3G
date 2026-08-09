# About this fork

Yes, this is vibecoded, most of the iOS 5 / iPod Touch 3G port work was done with Claude doing the actual debugging and patching, not me hand-writing C. It is not optimal. Some of the fixes are ugly, targeted patches instead of proper root-cause solutions (the BearSSL TLS bug in particular is patched at the symptom level, not actually fixed). But it works, and I got a 2010-era iPod Touch running Minecraft Classic, so I'm calling that a win.

Built with AI. If that offends you on a philosophical level, there's a 'back' button up there somewhere.

What actually changed to make this happen:

Built a working cross-compile toolchain: legitimately-sourced Xcode 3.2.6 / iOS SDK 4.3 running on a modern Mac (Sequoia, arm64), using old clang to emit assembly and modern as/ld to actually link it (old ld doesn't run on modern macOS at all).
Fixed a UIKit launch crash caused by missing crt1.o linkage — the binary was skipping the real Mach-O entry point entirely.
Fixed a deterministic SIGSEGV in BearSSL (br_multihash_init) caused by old clang miscompiling pointer offset math.
Patched a corrupted TLS ClientHello where old clang's T0 bytecode interpreter was writing garbage bytes instead of the protocol version — HTTPS still isn't fully working end to end (see known bugs below), but this got it further.
Bundled all game resources directly into the IPA (texture packs, sounds, music) so the app is playable offline on first launch, without depending on resources.download.minecraft.net or working HTTPS at all.
Fixed landscape rotation, which took way more archaeology through undocumented iOS 5-era UIViewController rotation behavior than it had any right to.
Supported systems

#ClassiCube runs on:

iOS - 5.0, maybe later (Tested on iPod Touch 3 / iOS 5.1.1)

# Known bugs:

Signing in / Multiplayer is non-functional due to some HTTPS thing
Maybe more
Rotating on the main sign-in screen crashes the app (in-game is fine)

# Compiling (iOS 5 / iPod Touch 3G)

This target needs a legacy toolchain, modern Xcode can't produce armv7/iOS 5 binaries anymore. So there's a few steps to compile. This was done under macOS 15.7.7 on Apple Silicon, this could potentially be different if you are using Intel and/or a different version of macOS.


You'll need:

A copy of Xcode 3.2.6 and the iOS 4.3 SDK. Not included in this repo so Apple doesn't sue me. Get these from your own Apple Developer account .
Theos installed at ~/theos, with the SDK and toolchain placed at:
~/theos/sdks/iPhoneOS4.3.sdk
~/theos/toolchain/iPhoneOS4.3/
ldid (for signing the binary, install via Homebrew: brew install ldid, or Theos usually pulls it in already).

Modern as/ld (already on your Mac) are used for assembling/linking only clang itself comes from the old toolchain, since old ld doesn't run on modern macOS at all.

Once set up:

cd ClassiCube-iPod3G
rm -rf build/ios ClassiCube-iPhoneOS.ipa Payload
make -f misc/ios/Makefile.oldios all
ldid -Smisc/ios/entitlements.xml build/ios/ClassiCube-iPhoneOS.app/ClassiCube
ldid -e build/ios/ClassiCube-iPhoneOS.app/ClassiCube
rm -f ClassiCube-iPhoneOS.ipa
rm -rf Payload
mkdir -p Payload
cp -R build/ios/ClassiCube-iPhoneOS.app Payload
mv Payload/ClassiCube-iPhoneOS.app Payload/ClassiCube.app
zip -r ClassiCube-iPhoneOS.ipa Payload

This produces ClassiCube-iPhoneOS.ipa, ready to install on a jailbroken iOS 5+ device (e.g. via ideviceinstaller, Cydia Impactor equivalents, or scp + installipa/AppSync).

Game resources (textures, sounds, music) are already bundled into the IPA under misc/ios/oldios_resources/game_resources/ and get auto-copied into the app's Documents/ folder on first launch, so it's playable offline without a working HTTPS resource download.

# Credits:

UnknownShadow200 and the ClassiCube team, for building and maintaining ClassiCube itself. None of this exists without their actual client.
Claude, did most of the actual debugging, patching, and staring at disassembly for this port.
Whoever's still out there in the jailbreak/legacy iOS scene, for keeping tools like Theos, ldid, and old SDK archives alive long enough for stuff like this to even be possible.
You, if you're reading this and actually try it on real hardware like I did, let me know if it works, breaks, or catches fire.



<img width="3000" height="4000" alt="20260809_140123" src="https://github.com/user-attachments/assets/3961cb0b-bb40-476a-824c-01afafe3955d" />
<img width="3000" height="4000" alt="20260809_140116" src="https://github.com/user-attachments/assets/a69c057b-f05d-4a69-af8e-9cbc2f5da58d" />
<img width="3000" height="4000" alt="20260809_140132" src="https://github.com/user-attachments/assets/d1193cf5-a09c-42f7-bf10-13c219e0085c" />
<img width="3000" height="4000" alt="20260809_140127" src="https://github.com/user-attachments/assets/28aa655a-90fc-415b-a04d-6e599f3c89aa" />

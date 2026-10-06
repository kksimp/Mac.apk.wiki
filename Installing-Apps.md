# Installing Apps

> **The first launch of any app is slow.** Mac.apk prepares an app the first time you install or open it, which can take up to a minute for a large one. It's working, not hanging. It happens once per app (and once more after a Mac.apk update), and later launches are fast. Please don't report the first launch as a freeze.

## Double-click an APK

Once [[Installation]] step 4 is done, double-clicking any `.apk` in Finder hands it to Mac.apk, which walks you through installing it. Split bundles (`.apkm`, `.xapk`, `.apks` and `.apkx`) work the same way: their parts are installed together as one app, the way Android installs them.

## Drag and drop

Drag an APK onto the Mac.apk window. Same result, handy when Mac.apk is already open.

## Install from an app store, inside Mac.apk

**Android app stores run on Mac.apk, and they can install apps.** You don't have to find APK files yourself.

### F-Droid

[F-Droid](https://f-droid.org) is the open-source Android app catalog. Install the F-Droid APK once, open it in Mac.apk, and browse and install from its whole catalog the way you would on a phone.

### Aurora Store

[Aurora Store](https://auroraoss.com) is an open-source client for the Google Play catalog. It runs on Mac.apk and installs from that catalog, so between it and F-Droid most of what you want is a search away.

> [!IMPORTANT]
> Aurora Store won't download anything until you give it a device profile. This is a one-time step inside Aurora itself.

Mac.apk reports itself honestly as a Mac.apk device; it doesn't pretend to be a certified Android handset. Google's servers only serve downloads to a device they recognise, so Aurora needs to be told which device to ask as. Aurora has this built in:

1. Open **Aurora Store** in Mac.apk.
2. Tap **More** (top right of the catalogue), then **Spoof manager**, then **Device**.
3. Select **Pixel Tablet**.
4. Restart Aurora Store when it prompts you.
5. **Sign in again.** This is required. The device profile is sent to Google only at sign-in, so changing it without a fresh login silently does nothing. Anonymous is the sign-in we test with; Aurora's own Google sign-in works too.

**Use the Pixel Tablet profile specifically.** Its architecture matches Mac.apk exactly, so the builds Google sends you are ones that actually run here. It's also the profile we test against, and the first thing we will ask about if you report a problem with a store-installed app. This is a normal Aurora feature and affects only which catalog Google shows you.

### Store installs ask for Touch ID

When F-Droid or Aurora Store installs or removes something, macOS asks you to authenticate with Touch ID or your password. That's deliberate and can't be turned off: an Android app should never be able to install or delete software without you personally approving it, so the approval is enforced outside the Android app entirely. See [[Design Decisions]].

### What stores can and can't do

You can browse, download, install, update and uninstall. An app a store updates keeps its data, and a store can open the app it just installed. You can't make purchases; [[For Developers and Publishers]] explains why.

## Which apps work?

The [compatibility list](https://github.com/kksimp/Mac.apk-Releases/blob/main/COMPATIBILITY.md) has every app tested by hand, and [[Known Issues]] covers problems in the current release.

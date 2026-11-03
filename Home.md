# Mac.apk Wiki

**Mac.apk runs Android apps natively on Apple Silicon Macs.** No emulator, no virtual machine, no Linux underneath. Apps launch as ordinary macOS processes, get their own windows and Dock icons, and draw through the Mac's GPU.

Mac.apk is in **alpha**. Some apps run beautifully, some run partially, and some don't run yet. It improves with every build.

![How an Android app runs on your Mac: the app code, native code and resources in an APK go through Mac.apk and come out as a real Mac app](https://raw.githubusercontent.com/wiki/kksimp/Mac.apk-Releases/images/how-mac-apk-works-overview.png)

**[Download the latest release](https://github.com/kksimp/Mac.apk/releases/latest)** · **[Which apps work?](https://github.com/kksimp/Mac.apk/blob/main/COMPATIBILITY.md)**

## Getting started

- **[[Installation]]**: what you need, the four one-time setup steps, and updating Mac.apk.

## Installing apps

- **[[Installing Apps]]**: double-click an APK or drag it onto the window.
- **[[App Stores]]**: install from F-Droid, Aurora Store and the Epic Games Store inside Mac.apk, signing in, and the one setup step Aurora needs.
- **[[How Apps Are Installed]]**: what's inside an installed app, where its data lives, why the first launch is slow, and how much space apps take.
- **[[Managing Apps]]**: uninstalling, where saves go, updating, and starting an app over.

## Using apps

- **[[Controls and Input]]**: trackpad, mouse wheel, keyboard, Android TV apps, the Controls menu, game controllers and game launchers.
- **[[Windows and Appearance]]**: the back button, resizing and rotating, dark mode, copy and paste, Now Playing.
- **[[Files and Privacy]]**: shared storage, your folders and photos, permissions, location and the microphone.
- **[[Google Accounts and Play Services]]**: signing in, licence checks, and what Mac.apk's built-in Play Services can do.
- **[[Google Play Store]]**: installing the real Play Store and Google services, the Use Google GMS switch, and installing apps from Play

## Flags and advanced settings

- **[[Flags]]**: how to change an app's behaviour with a flag, plus fixes for common problems.
- **[[Flags Reference]]**: every flag we support, with defaults.
- **[[Developer Menu]]**: the hidden settings for testing and bug reports, and how to unlock them.

## Help

- **[[Known Issues]]**: problems in specific apps in the current release.
- **[[Troubleshooting]]**: answers to the questions people ask most.
- **[[Reporting Problems]]**: what to put in a bug report and where to find logs.

## About Mac.apk

- **[[How Mac.apk Works]]**: the architecture, at a high level.
- **[[Design Decisions]]**: why Mac.apk works the way it does, and what it won't do.
- **[[For Developers and Publishers]]**: ads, in-app purchases, partnerships, and opting out.

## Links

- Project page: https://projects.voltare.us/macapk
- Open-source DEX converter: [dex2jvm](https://github.com/kksimp/dex2jvm)
- Contact and commercial licensing: Kaleb@voltare.us

# Files and Privacy

## Shared storage

Every app sees the same storage, the way apps on a phone share the phone's internal storage. A folder one app makes there shows up in the others, so a game launcher can hand an emulator a file by its path, just as it would on a phone. On your Mac that storage is the folder `~/Library/Application Support/MacApk/sdcard`.

Each app's own `Android/data`, `Android/obb` and `Android/media` folders stay private to that app, as on a phone. The rest of an app's private data (settings, saves, accounts) is in the app's own folder, not in shared storage. See [[How Apps Are Installed]].

Apps installed before storage was shared move their own top-level folders into it the first time they open. If two apps had a folder with the same name, the folders are merged and nothing is overwritten.

## Your Mac folders

Some of the shared folders are your real Mac folders:

| In the app | On your Mac |
|---|---|
| Pictures | `~/Pictures` |
| Movies | `~/Movies` |
| Music | `~/Music` |
| Download | `~/Downloads` |
| Documents | `~/Documents` |

So a photo one app saves shows up in Finder and in other apps. The camera folder, DCIM, stays in shared storage.

To keep Android apps out of these Mac folders, open **Settings** in Mac.apk and turn off **Use my Mac's Downloads, Documents, Pictures, Movies and Music** under **App data**. Each app switches to ordinary folders in shared storage the next time it opens. Your files stay in your Mac folders. Turn it back on and the next launch uses your Mac folders again, moving in anything apps saved in the meantime.

## Photos

A gallery app asks for Android's photos permission first. Once you allow it, the app shows the pictures in those folders and your **Photos library**. Photos access is read-only: an Android app can view your Photos library but never change or delete anything in it.

## File managers

A file manager needs Android's **All files access**, which Mac.apk asks for the same way Android does.

## Two layers of permission

Android apps on Mac.apk go through Android's permission prompts and, on top of those, macOS's own. macOS asks once per app before it lets the app read your Photos library, Documents or Downloads.

> [!NOTE]
> Be choosy about which apps you let in. Android's permissions cover an app's Java code, but an app with native code can read the shared folders without asking. macOS's prompts still protect Documents, Downloads, Desktop and your Photos library. An Android app runs with your user account's permissions like any other Mac app, so only install APKs you trust.

## Location

Apps that use your location get your Mac's, from macOS Location Services. The first time an app asks, Mac.apk asks whether that app may use your location, the same as Android does. macOS also asks once whether **Mac.apk Location** may use Location Services. You can change the macOS side in **System Settings → Privacy & Security → Location Services**.

## Microphone

Apps that record audio use your Mac's microphone, and macOS asks before an app can use it. To turn the microphone off for an app completely, set `MACAPK_MIC=0`. See [[Flags Reference]].

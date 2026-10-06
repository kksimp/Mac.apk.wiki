# Managing Apps

## Every app is a real Mac app

Installing an Android app gives it its own entry in your **Applications** folder, with its own name and icon. "Crossy Road" becomes a Mac app called Crossy Road, launchable from the Dock, Spotlight or Launchpad, and pinnable like anything else. You don't need to open Mac.apk first.

## Saved data lives inside the app

**An Android app's saved data lives inside its own `.app`**, the same way the app does. One app, one bundle, nothing scattered around your home folder. That has one consequence worth knowing:

> [!WARNING]
> Dragging an Android app to the Trash takes its saved data with it. Uninstall from the Mac.apk control panel instead.

Because the saves live inside the bundle, trashing the app yourself destroys them, and nothing warns you, because as far as macOS is concerned you just deleted an app.

## Uninstalling the right way

Uninstalling from the Mac.apk control panel shows you how much saved data there is, sets that data aside before removing the app, and puts it back if you reinstall the same version. If you want the data destroyed too, there's a checkbox for that in the confirmation.

Kept data is matched **per version**. Reinstalling the exact version you removed restores your saves; installing a different version starts fresh and leaves the old data waiting for its own version.

The control panel is the place to see everything you have installed, and it names exactly what is about to go before it removes anything.

## Updating apps

An app updated through F-Droid or Aurora Store keeps its data. After a Mac.apk update, each app's next launch can be slow while Mac.apk re-prepares it.

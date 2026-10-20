# Managing Apps

The Mac.apk window lists every Android app you've installed. Right-click an app there for **Get Info…**, **Uninstall** and more.

## Uninstalling

Uninstall from the Mac.apk window: right-click the app and choose **Uninstall**. The confirmation tells you how much saved data the app has. Mac.apk sets that saved data aside, then moves the app and the rest of its data folder to the Trash. If you reinstall the same version later, your saves come back. If you'd rather delete the saves too, tick the checkbox in the confirmation.

Saves are kept **per version**. Reinstalling the exact version you removed restores them. Installing a different version starts fresh, and the old saves wait for their own version.

Files an app saved to shared storage, such as Download or Pictures, stay where they are, the same as on a phone. See [[Files and Privacy]].

## Dragging an app to the Trash

You can, and it removes the app, but its data stays behind in `~/Library/Application Support/MacApk`, the way most Mac apps leave theirs. Put the app back from the Trash and it opens with its data as before. If you're done with the app, open **Settings → App data → Open App Data Folder** in Mac.apk and delete the app's folder, or uninstall from the Mac.apk window next time.

## Updating an app

- **From a store:** F-Droid and Aurora update apps the way they do on a phone, and the app keeps its data.
- **From an APK:** right-click the app, choose **Get Info…**, then **Update from APK…**, and pick the newer APK.

## Starting an app over

**Get Info… → Reset app (deletes saves)…** deletes the app's saved data and unpacks it again from its APK, so it starts as if newly installed. There's no undo.

You can also clear an app's data by hand: quit the app, open **Settings → App data → Open App Data Folder**, and delete the app's folder. The app starts fresh the next time it opens.

## After updating Mac.apk

Your apps and their saves are untouched. Each app's next launch can be slow while Mac.apk prepares it for the new version.

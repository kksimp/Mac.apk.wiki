# Troubleshooting

### An app is stuck on a blank window or its logo the first time I open it

The first launch of an app is slow: Mac.apk prepares its code once, which can take up to a minute for a large app. The same happens once after each Mac.apk update. Later launches are fast. Some games (Asphalt Legends, for example) also take extra time the first time they start after macOS clears its graphics cache.

### Double-clicking an APK opens a different app

Redo [[Installation]] step 4 (**Settings → File types → Make Default**). If it still opens elsewhere, select any `.apk` in Finder, press **⌘I**, choose **Mac.apk** under **Open with**, click **Change All…**, and tell us in [issue #1](https://github.com/kksimp/Mac.apk/issues/1).

### Aurora Store won't download anything

It needs the **Pixel Tablet** device profile and a fresh sign-in afterwards. See [[App Stores]].

### "Sign in with Google" does nothing in an app

Some apps require Google's own signed Play Services, which Mac.apk honestly doesn't have. Use the app's other sign-in options. See [[Google Accounts and Play Services]], and [[Google Play Store]] if you want to run Google's own Play services.

### I can't buy anything in an app

In-app purchases aren't available on Mac.apk. See [[For Developers and Publishers]].

### Mac.apk asks for Touch ID when a store installs an app

That's on purpose, and you can't turn it off. See [[App Stores]].

### I trashed an app. Are my saves gone?

No. An app's data lives in its own folder in `~/Library/Application Support/MacApk`, and trashing the app leaves that folder alone. Put the app back from the Trash and it opens with its data. To remove the data as well, delete the app's folder (**Settings → App data → Open App Data Folder**). See [[Managing Apps]].

### An app's sign-in opens in a small window, not my browser

That's on purpose. When an app's sign-in page hands you back to the app, Mac.apk opens it in its own sign-in window, which closes by itself once you're signed in. Type your password there: your browser's saved passwords and passkeys aren't available in it. Signing in to a Google account still opens in your Mac's browser. See [[App Stores]].

### Scrolling doesn't work in RetroArch's menu

RetroArch ignores the mouse in its menu until you turn on **Settings → User Interface → Mouse Support** inside RetroArch, the same as on a phone. Click-and-drag and two-finger trackpad scrolling work without it.

### A game ignores the keyboard

Try the window's **Controls** menu: **Arrow Keys as D-pad**, **Tilt Control** or **Space Bar Taps Center**. See [[Controls and Input]].

### Does Mac.apk work on an Intel Mac, or on macOS before 26.4?

No, and it won't. See [[Design Decisions]].

### Something else is wrong

Check [[Known Issues]] and the [compatibility list](https://github.com/kksimp/Mac.apk/blob/main/COMPATIBILITY.md), then [[report it|Reporting-Problems]].

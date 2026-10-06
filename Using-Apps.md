# Using Apps

Android apps on Mac.apk are Mac apps: they appear in the Dock, get their own windows, and follow your Mac's settings.

## Trackpad and keyboard

Click to tap, click and drag to swipe or drag. Two fingers on the trackpad act as two fingers on a phone screen: pinch to zoom, and apps that need a two-finger hold or gesture receive it. In text fields the Mac keyboard types as usual.

## Game controls

Each app window has a **Controls** menu in the menu bar. It picks one input mode at a time for that app, and Mac.apk remembers the choice per app:

- **None**: the keyboard reaches the app as a keyboard (the default).
- **Arrow Keys as D-pad**: the arrow keys become a game controller's d-pad. For games that move with a controller but not a keyboard (Among Us, for example).
- **Tilt Control**: the arrow keys tilt the "phone". Left and Right roll it, Up and Down pitch it, and it springs back level when you let go. For games you steer by tilting (Temple Run 2, Asphalt Legends). A game controller's left stick tilts the phone too while this is on.
- **Space Bar Taps Center**: the space bar taps the middle of the screen, and holding it holds the tap. For one-button games.
- **Key-binding profiles**, listed below the modes when an app has one: keys mapped to taps on the screen.

**Game controllers** connected to your Mac (Xbox, PlayStation, and others macOS supports) show up in Android apps as game controllers, buttons and sticks included. Vibration isn't supported yet.

## Going back

Every app window has a back button (**‹**) in its title bar, next to the red, yellow and green buttons. It's Android's Back button: it goes back one screen, closes a menu or dialog, or does whatever the app does on Back (a game might open its pause menu). **Esc** and **Cmd+[** do the same. On an app's main screen, Back hides the app the way an Android phone sends it to the background; click its Dock icon to bring it back where you left off.

## Resizing and rotating

App windows are ordinary Mac windows. Drag an edge or corner, tile with macOS window tiling, or click the green button for full screen, and the app re-lays itself out for the new size, the way an Android app does when a tablet or foldable changes shape. **View → Rotate** (**⌘R**) turns the window between portrait and landscape at any time. An installed app opens at a size that suits your display and the app's own orientation.

## Dark mode

Apps follow your Mac's appearance, live. Switch macOS between Light and Dark while an app is open and most apps change with it right away. Apps with their own theme setting keep using that. To keep apps light regardless, set `MACAPK_FOLLOW_SYSTEM_APPEARANCE=0` (see [[Flags]]).

## Copy and paste

Copy and paste work both ways between Android apps and your Mac. In a text field, **Cmd+C**, **Cmd+X**, **Cmd+V** and **Cmd+A** work as in any Mac app, and text an Android app copies lands on the Mac clipboard.

## Your files and photos

Android apps see the standard shared folders a phone has, and on Mac.apk those are **your real Mac folders**: an app's Pictures, Movies, Music, Download and Documents are your `~/Pictures`, `~/Movies`, `~/Music`, `~/Downloads` and `~/Documents`, shared by every app the way a phone's storage is. Each app's private data stays inside the app.

- A **gallery** app asks for Android's photos permission first. Once allowed, it shows the pictures in those folders and your **Photos library**, read-only: an Android app can view your Photos, never change or delete them. macOS also asks, once per app, before an app reads your Photos library, Documents or Downloads.
- A **file manager** needs Android's **All files access**, which Mac.apk asks for the way Android does.

> [!NOTE]
> Be deliberate about which apps you let in. Android's permission is enforced for an app's Java code, but an app that ships native code can read the shared folders without it. macOS's own prompts still protect Documents, Downloads, Desktop and your Photos library.

## Location

Apps that use your location get the Mac's, from macOS Location Services. The first time an app asks, Mac.apk asks you whether that app may use your location, the way Android does, and macOS asks once whether **Mac.apk Location** may use Location Services. You can change the macOS side in System Settings → Privacy & Security → Location Services.

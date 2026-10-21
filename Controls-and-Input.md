# Controls and Input

## Trackpad and mouse

Click to tap. Click and drag to swipe or drag. Two fingers on the trackpad act like two fingers on a phone screen: pinch to zoom, twist to rotate, and apps that need a two-finger hold or gesture get one. A two-finger pan moves content as far as your fingers move.

Apps see your mouse as an Android mouse: right-click and middle-click reach the app (right-drag tilts or rotates a map), Shift, Ctrl, Option and Command travel with clicks and drags, the back and forward side buttons go Back and Forward, and moving the pointer over an app shows hover effects.

If swipes in a game go too far or not far enough, the `MACAPK_SCROLL_SCALE` flag adjusts them. See [[Flags Reference]].

## Mouse wheel

The mouse wheel scrolls lists, pages and web pages in every app, the way a mouse does on Android, and it scrolls whatever is under the pointer. It never taps or opens the row under the pointer. Full-screen apps that read the mouse themselves get the wheel too.

One exception is RetroArch. Like on a phone, its menu ignores the mouse until you turn on **Settings → User Interface → Mouse Support** inside RetroArch. Click-and-drag and two-finger trackpad scrolling work without it.

## Keyboard

In text fields the Mac keyboard types as usual, and **⌘C**, **⌘X**, **⌘V** and **⌘A** work as in any Mac app. Inside web pages in an app (a sign-in page, for example), **⌘X**, **⌘C**, **⌘V**, **⌘A** and **⌘Z** work too. **Esc** and **⌘[** are Android's Back button (see [[Windows and Appearance]]).

## Android TV apps

Apps made for Android TV work from the Mac keyboard as if it were the TV remote: the **arrow keys** move between items, **Enter** selects, and **Esc** goes back. With the mouse, click an item to highlight it and click again to open it. Apps that only offer an Android TV launcher entry, such as SmartTube, open like any other app. The arrow keys and **Tab** also move between buttons in ordinary apps.

## The Controls menu

Each app has a **Controls** menu in the menu bar. It sets one input mode at a time for that app, and Mac.apk remembers your choice per app.

| Mode | What it does | Good for |
|---|---|---|
| **None** | The keyboard reaches the app as a keyboard. This is the default. | Most apps |
| **Arrow Keys as D-pad** | The arrow keys act as a game controller's d-pad. | Games that move with a controller but not a keyboard, such as Among Us |
| **Tilt Control** | The arrow keys tilt the "phone". Left and Right roll it, Up and Down pitch it, and it springs back level when you let go. A controller's left stick tilts it too. | Games you steer by tilting, such as Temple Run 2 and Asphalt Legends |
| **Space Bar Taps Center** | The space bar taps the middle of the screen, and holding it holds the tap. | One-button games |
| **Key-binding profiles** | Keys mapped to spots on the screen. Listed under the modes when an app has one. | Games with a profile |

## Game controllers

Controllers connected to your Mac (Xbox, PlayStation and others macOS supports) show up in Android apps as game controllers, with their buttons and sticks. Vibration isn't supported yet.

## Game launchers

Game launchers and frontends such as iiSU can see your other installed Android apps, show their icons, and start them, including launching a game straight into RetroArch. A controller button press counts as you using the app, so a launcher you drive with a controller can start other apps the same as with a click.

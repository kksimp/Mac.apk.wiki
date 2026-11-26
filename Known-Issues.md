# Known Issues

Problems in specific apps in **v1.0.2404**. For the full per-app picture, see the [compatibility list](https://github.com/kksimp/Mac.apk/blob/main/COMPATIBILITY.md).

- **FluffyChat** shows a white screen when it starts. A fix is planned.
- **Saber** shows a black screen when it starts. A fix is planned.
- **NewPipe** video can stall and buffer, the same as in other apps. A fix is planned.
- **In games, the mouse does not act as touch** in Minecraft (looking around), Subway Surfers, Alto's Adventure, Fruit Ninja and Temple Run 2. A planned optional control will make the mouse act as touch.
- **F-Droid installs one app at a time.** If you tap Install on several apps, the later ones show "waiting to start download" until the earlier downloads finish. When an app's turn comes, Mac.apk asks for Touch ID before it installs.
- **The first launch of each app after an update is slower, once.** Mac.apk rebuilds the app's converted code and native translations for the new version; every launch after that is back to normal speed.
- **Google Play is extra slow on its first launch after an update.** After Mac.apk updates, every app re-optimizes its code once on its next launch. Most apps take a few seconds. Google Play takes much longer: the Play Store is usable in about 10 seconds, but Play as a whole takes roughly 30 to 40 seconds, because Google Play services re-optimizes too. The Play window stays up and shows it loading. Later launches are fast.
- **On macOS 27, use v1.0.1702 or later.** Earlier versions freeze Unity games (Subway Surfers, Crossy Road and others) on an empty window at startup on macOS 27.
- **Among Us** moves with the keyboard only when you turn it on: open the app's **Controls** menu and choose **Arrow Keys as D-pad**, then move with the arrow keys. The on-screen joystick (click and drag) works either way.
- **Swipe-steering games** (Subway Surfers) may feel twitchier with v1.0.2303's trackpad scrolling. `MACAPK_SCROLL_SCALE=0.5` brings back the old feel; see [[Flags Reference]].
- **Rocket League Sideswipe:** the first launch after an install stays black for a while before the game appears.
- **Geometry Dash Meltdown:** its full-screen ads play, but the game still breaks after one.
- **Asphalt Legends** can sit on its logo for about half a minute the first time it starts after macOS clears its graphics cache (after an update, for example). It's preparing its shaders, not frozen.
- **Hill Climb Racing 1.71.1** crashes at startup. 1.72.2 works.
- **Hill Climb Racing 2 1.76.0** does not start: its protected native library stops it before the first screen.
- **ytdlnis:** its preview player pauses for a while about 13 seconds into a video, because YouTube slows that kind of request. Downloads are not affected. Searching or pasting a link can crash inside ytdlnis's NewPipe extractor (also on phones); set ytdlnis's Settings > General > Data fetching extractor to yt-dlp.
- **SmartTube** (Android TV) has not been tested on this release.
- **Thunderbird:** Sign in with Google works, but logging in to Thunderbird itself fails.
- **Fortnite** doesn't run: it stops at Epic's anti-cheat, which Mac.apk doesn't and won't get around.
- Some apps still run only partially or not at all; see the [compatibility list](https://github.com/kksimp/Mac.apk/blob/main/COMPATIBILITY.md).

Older releases' notes are on the [Releases page](https://github.com/kksimp/Mac.apk/releases).

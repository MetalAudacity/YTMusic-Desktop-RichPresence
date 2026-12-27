# YT Music Desktop

A lightweight native Windows desktop player for [YouTube Music](https://music.youtube.com/). It opens the official site edge-to-edge in an embedded Microsoft Edge WebView2 window, so you can sign in to your account and use your existing library.

## Features

- Persistent browser profile and sign-in
- Full-window player with no extra browser toolbar
- Dark Windows title bar and rounded window corners
- Pop-up links open in the current window
- Searchable settings window with Appearance, Integrations, Playback, and Listening history categories
- Dark, light, and custom-CSS themes for Settings, plus separate YouTube Music themes
- Custom CSS editor that previews Settings styling and applies CSS to YouTube Music
- Optional Discord Rich Presence for the current track
- Optional Last.fm scrobbling and local listening stats
- Optional global play/pause, previous, and next media keys

Right-click the system tray icon to open Settings, view listening stats, or exit. Double-click the icon to open Settings; the same commands are also available from the window's system menu. Settings offers searchable categories and a `Ctrl+K` shortcut to focus search.

Settings appearance can be dark, light, or custom CSS. The separate YouTube Music theme can be set to the site's default, dark, light, AMOLED black, or custom CSS only. Custom CSS is previewed in Settings and applied to `music.youtube.com`; it is saved locally. CSS selectors for the Settings window include `.settings-app`, `.sidebar`, `.settings-card`, `.setting-row`, and `.button`.

Discord Rich Presence requires the Discord desktop app to be running and the numeric Discord Application ID in the `YTMD_DISCORD_APPLICATION_ID` Windows environment variable. To set it for the current PowerShell session, run `$env:YTMD_DISCORD_APPLICATION_ID = "YOUR_NUMERIC_APPLICATION_ID"` before launching the app. For a persistent user variable, run `setx YTMD_DISCORD_APPLICATION_ID "YOUR_NUMERIC_APPLICATION_ID"` and restart the app from a process with the updated environment. Last.fm requires an API key and secret from a Last.fm API account; the key, secret, and linked session are stored in Windows Credential Manager. In Settings, enter the credentials, choose **Authorize in Last.fm**, approve access in your browser, then choose **Finish linking**. Link the account before enabling scrobbling. Last.fm requires you to provide your own API credentials.

Tracks are added to local listening history after at least half of the track has played (up to four minutes). When Last.fm is linked and scrobbling is enabled, those tracks are also sent to Last.fm. With Discord enabled, current track details are shared with the Discord desktop client over its local IPC connection. Listening history, settings, and the WebView2 browser profile stay under `%LOCALAPPDATA%\YTMusicDesktop`.

## Build

Requirements: Windows, Visual Studio 2022 with the C++ desktop development tools and Windows SDK, and the Microsoft Edge WebView2 Runtime.

Run `.\build.ps1` from a PowerShell terminal. To build by double-clicking and keep the result visible, run `build.cmd`. Close YT Music Desktop before rebuilding; the script will explain if the executable is still in use.

```powershell
.\build.ps1
```

The script downloads the official WebView2 SDK NuGet package and builds a 64-bit release executable at `build\Release\YTMusicDesktop.exe`. The SDK package and build output are local-only and are not included in the source.

The first launch uses your existing Microsoft account sign-in flow. Browser data is stored under `%LOCALAPPDATA%\YTMusicDesktop\WebView2`.

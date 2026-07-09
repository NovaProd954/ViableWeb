# Minimal Browser (Android / Chromium WebView)

A minimal, fully working Android web browser built on Android's `WebView`
(which is powered by Chromium — Google ships Chromium as the Android
System WebView on real devices). No Chromium source compiling needed.

## Current features
- Address bar: type a URL, or type a search term to search Google
- Back / Forward navigation buttons
- Reload button
- Loading progress bar
- Hardware back-button navigates page history before exiting the app

## How to run it

1. Install [Android Studio](https://developer.android.com/studio) (free).
2. Open Android Studio → **Open** → select this `MinimalBrowser` folder.
3. Let Gradle sync (first time may take a few minutes to download dependencies —
   needs internet).
4. Create/select an emulator (**Device Manager**) or plug in an Android phone
   with USB debugging enabled.
5. Click the green **Run ▶** button.

The app will install and launch, loading Google's homepage by default.

## Project structure
```
MinimalBrowser/
├── build.gradle                # project-level Gradle config
├── settings.gradle
├── gradle.properties
└── app/
    ├── build.gradle             # app dependencies, SDK versions
    └── src/main/
        ├── AndroidManifest.xml  # permissions (INTERNET), app entry point
        ├── java/com/mybrowser/minimal/MainActivity.kt  # all browser logic
        └── res/
            ├── layout/activity_main.xml  # toolbar + address bar + WebView
            └── values/                    # strings, colors, theme
```

## Planned future features (full-featured version)
- Multiple tabs
- Bookmarks
- Browsing history
- Download manager
- Find-in-page
- Incognito/private mode
- Custom home page / new tab page
- Settings (JS toggle, ad-block, dark mode for pages)

Just say the word when you're ready to add these and I'll extend this project.

## Notes
- `minSdk 24` (Android 7.0+) — covers the vast majority of active devices.
- Uses Kotlin + AndroidX + Material Components.
- No API keys, no third-party servers — everything runs on-device via WebView.

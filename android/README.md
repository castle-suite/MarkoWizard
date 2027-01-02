# MarkoWizard for Android

A thin app around the server's own pages: it asks for the server's address once and then
shows the same interface as the browser. There's no copy of the pages here, so the app
follows the server's version by itself, and only changes when the Android side does.

What it adds to the page is what a browser would do: the back button, and links that leave the
server opening in the browser. Saved runs are kept in the app, as a browser keeps its own, so
the ones saved elsewhere aren't there.

Android 10 or later, with an up-to-date WebView.

## Build

It takes a JDK (17 or later) and the Android SDK, found through `ANDROID_HOME`:

```sh
./gradlew assembleDebug          # app/build/outputs/apk/debug/app-debug.apk
./gradlew testDebugUnitTest lintDebug
```

The debug build installs next to the released app. `-PappVersion=1.2.3` sets the version.

## Release

`release.yml` builds the app with each version of the server, signs it and attaches it to the
GitHub release as `MarkoWizard.apk`. The key is in two repository secrets, `ANDROID_KEYSTORE_BASE64` and
`ANDROID_KEYSTORE_PASSWORD`. Every version must be signed with the same key, or Android refuses
the update. Without the key, `assembleRelease` makes an unsigned APK.

## How it's made

| File | What |
| --- | --- |
| `MainActivity.kt` | The screens, the WebView, and what the page asks for |
| `assets/shell.js` | Runs in the page, before its scripts: downloads, dialogs, shared files |
| `Server.kt`, `Address.kt` | Finding the server from what was typed |
| `Files.kt`, `Shared.kt` | Downloads and temporary files; files from other apps |

The code is the same as in the other [Castle](https://castle.dev.br) apps (it comes from
[PapeRanger](https://github.com/castle-suite/PapeRanger/tree/main/android)), so some of it has no
use here, such as files shared from other apps: a fix belongs in all of them. What's this app's
own is the name, colors, icon and application id, in the resources and `app/build.gradle.kts`.

Only the server's own address can talk to the app (`castleNative`). Signing in through a
proxy's page works, because those pages open in the app too, but they get no access to it.

The page has two things to do with the app, both in `web/theme.js`: call
`castleApp.changeServer()`, and close the theme picker on the `castle:back` event.

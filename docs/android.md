# Android app

The [web application](web-app.md) has an app for Android. It opens your server like the browser does,
with its own icon and the whole screen for the report.

It needs Android 10 or later, and a MarkoWizard server you can already open in the phone's browser
(see [Web Application](web-app.md)).

## Install

1. On the phone, download
   [MarkoWizard.apk](https://github.com/castle-suite/MarkoWizard/releases/latest/download/MarkoWizard.apk) from the
   latest release and open it. Android asks you to allow installing apps from your browser.
2. Open MarkoWizard and type the address you use in the browser, such as `192.168.0.10:8000` or
   `https://markowizard.example.com`.
3. On recent Android versions, allow access to devices on your network when asked: that's how the
   app reaches a server at home.

The server does the math and downloads the prices, so the app needs to reach it to work. Saved runs
are kept in the app, as each browser keeps its own: the ones saved elsewhere don't appear in it.

## Changing servers

Tap the palette button at the top right, then **Change server**. You can also hold the app's icon on
the home screen and pick it there, which works with any server version.

## Updating

The app shows the server's own pages, so new features arrive when you
update the server. It works with servers on v0.3.1
or later. The app doesn't
update itself: to get a newer one, download it again and install it over the old one.

Every release is signed with the same key, whose SHA-256 fingerprint is:

```
96:B7:01:5D:17:11:95:3E:AE:27:84:4F:37:C0:88:C8
4F:E0:49:B3:EE:22:93:E2:7C:0E:07:1C:88:45:8B:04
```

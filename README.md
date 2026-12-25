# Router Manager (مدير الراوتر)

Android app for the ZTE ZXHN H168N V3.1 that Etisalat (WE) ships in Egypt.

- Connected device list (name, IP, MAC) from the router's own `Query_AccessDevice` handler
- Block / unblock a device through the router's WLAN MAC filter (deny list)
- Wi-Fi name and password via `/wizardcontrol.html`
- Reboot, error log, WAN status, phone-side speed test
- Phone-side internet schedule (the router has no scheduler)
- In-app update from `manifest.json` in this repo

Not possible on this model: per-device GB, package percentage (Etisalat account), a schedule inside the
router, a guest network, a per-device speed slider.

## Build

```
bash build.sh
```

Needs an Android SDK (build-tools + platform android-35) and a JDK 17. The script runs
aapt2, javac, d8, zipalign and apksigner. The signing key is kept outside the repo; every build must use
the same key so updates install over the old version.

Package: `com.routermanager.app` · minSdk 23 · targetSdk 34 · version 1.0 (versionCode 1)

## Update channel

`manifest.json` holds versionCode, versionName, apkUrl and sha256. The app checks it on launch and from
Settings, downloads the APK, verifies the sha256 and opens the package installer.

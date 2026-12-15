# Skybound Sprint — Android Studio & Google Play Guide

This project packages **Skybound Sprint** (an original 3-lane endless runner with Kavi, Zara, Bolt-9, and Astra) into an Android app with **Google AdMob** monetization (Banner, Interstitial, and Rewarded Video ads).

## 1. Open & Test in Android Studio
1. Extract this ZIP folder and open it in **Android Studio**.
2. Let Gradle sync (requires internet on your PC to download AndroidX & Google Mobile Ads dependencies).
3. Run on an Android emulator or physical phone. Currently it uses **Google's official test AdMob IDs**, so you can safely test ads without risking your AdMob account.

## 2. Connect Your Own AdMob Account (To Earn Money)
1. Create an account at [Google AdMob](https://admob.google.com/) and register your app.
2. Create three Ad Units: **Banner**, **Interstitial**, and **Rewarded**.
3. Replace the test App ID in `app/src/main/AndroidManifest.xml` (`com.google.android.gms.ads.APPLICATION_ID`).
4. Replace the three test Ad Unit IDs in `app/src/main/res/values/strings.xml`.
5. Update `applicationId` in `app/build.gradle.kts` to your own unique reverse-domain package name (e.g., `com.yourname.skyboundsprint`).

## 3. Build & Upload to Google Play Console
1. In Android Studio, click **Build → Generate Signed Bundle / APK → Android App Bundle (.aab)**.
2. Create a new upload keystore (back it up safely!) and build the `release` `.aab`.
3. In [Google Play Console](https://play.google.com/console), create your app, upload the `.aab`, add a Privacy Policy URL (required because the app uses AdMob), complete the Data Safety & Content Rating forms, and submit for review.
 

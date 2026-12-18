# GymRAT APK project

This wraps the GymRAT app (everything in `www/`) in a real Android app using Capacitor 8. The app files are bundled inside the APK. There is no server and no hosting, and each phone keeps its own data.

## Option A: build in the cloud (nothing to install on your computer)

1. Create a free GitHub account, then a **private** repository.
2. Upload this whole folder, including the hidden `.github` folder. If your file manager hides it, use `git push`, or create the file in GitHub with Add file > Create new file and the name `.github/workflows/build-apk.yml`, then paste the contents of that file.
3. Open the repository's **Actions** tab, choose **Build APK**, and click **Run workflow**. It takes a few minutes.
4. Open the finished run, scroll to **Artifacts**, and download **GymRAT-apk** (a zip containing `app-debug.apk`).

## Option B: build on your own computer

You need Node 22+ and Android Studio (it brings the Android SDK and the right JDK).

    npm install
    npx cap add android
    npx @capacitor/assets generate --android
    npx cap sync android
    cd android && ./gradlew assembleDebug      # on Windows: gradlew.bat assembleDebug

The APK is at `android/app/build/outputs/apk/debug/app-debug.apk`. Opening the `android` folder in Android Studio and choosing Build > Build APK(s) does the same.

## Install on the phone

Copy `app-debug.apk` to the phone (USB, Drive, or message it to yourself) and open it. Android will ask you to allow installs from that app (Files, Chrome, etc.). If Play Protect warns that the app is unrecognized, choose Install anyway. That warning is normal for apps that aren't from the Play Store.

## Updating later

APKs built in the cloud are signed with a new throwaway key every time, so Android refuses to install a newer one over an older one. When you update: on the Gear tab choose **Export backup**, uninstall the old GymRAT, install the new APK, then choose **Import backup**. Building on the same computer every time (Option B) keeps the same key, so updates install over the old app and keep the data.

## Moving data from the web version

The APK has its own storage, separate from the web version. In the web version choose Export backup on the Gear tab, then Import backup in the APK.

## Changing the app

Edit the files in `www/`, then rebuild.

## License

GymRAT is free software, released under the GNU General Public License v3.0 or later (see `LICENSE`). You may use, study, change and share it, and if you distribute a modified version or an APK, you must make the corresponding source code available under the same license. Third-party notices are in `NOTICE.md`.

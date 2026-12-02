# Work Hour Tracker — Android project

Personal Android app for MUSTAK MUJAHIT (Employee ID: 784453).

## Features
- Select month and year
- Enter working time for each day in `hh:mm` format (example: `8:30`)
- Food count per day (defaults to `0`)
- Automatic monthly total hours and food count
- Set an hourly rate (৳) and calculate estimated total earning
- Saves entries locally on the device using Android DataStore

## Open and build
1. Install Android Studio.
2. Choose **Open** and select this project folder.
3. Allow Gradle sync to finish.
4. Connect an Android phone with USB debugging enabled, or create an emulator.
5. Press **Run** to install the app.

The project uses Android Gradle Plugin 8.7.3, Kotlin 2.0.21, compile SDK 35, and minimum Android 6.0 (API 23).

## Notes
- Hourly rate starts at ৳56.83 and can be changed at any time.
- Enter hours as `hours:minutes`, e.g. `8:00`, `7:30`. Decimal hours are also accepted.
- Earnings are calculated from recorded working minutes × hourly rate.
- Records are stored locally on the phone; they are not uploaded to a server.


    ## Build an APK automatically with GitHub Actions
    1. Create a new GitHub repository and upload the contents of this project.
    2. Open the repository's **Actions** tab.
    3. Run **Build Android APK** (or push to the `main` branch).
    4. When the workflow finishes, open its run and download the `Work-Hour-Tracker-APK` artifact.
    5. Extract the artifact and install `app-debug.apk` on your Android phone. You may need to allow installation from that source.

    This repository includes `.github/workflows/android.yml` to build the APK in GitHub's Android build environment.
    
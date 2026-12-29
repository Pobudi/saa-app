# SAA-C03 Recap: Android app

An offline flashcard and exam-question app for AWS SAA-C03 covering every content section of Stephane Maarek's course (4–32), plus cards for exam-guide topics the course doesn't cover, marked "beyond the course". 486 flashcards and 303 exam questions.
Tick finished sections in **Settings**. Mixed review only draws from ticked sections.
Everything is bundled in the APK: no network access, and progress is stored on the phone.

## Build the APK

Requires **Node 24+**, **JDK 21** and the **Android SDK** (Android Studio installs it).

```bash
npm ci
npx cap sync android
cd android && ./gradlew assembleDebug
# -> android/app/build/outputs/apk/debug/app-debug.apk
```

Or open the `android/` folder in Android Studio and choose **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.

### Without a local Android setup
Push this folder to a GitHub repo. `.github/workflows/build-apk.yml` builds the APK on every push to `main`, and you can download it from the run's **Artifacts**.

## Install on the phone
Copy `app-debug.apk` to the phone and open it. Android asks you to allow installs from that source once.
Or, with USB debugging on: `adb install -r app-debug.apk`

## Updating content
Card and question data lives in `www/data.js`. After editing, run `npx cap sync android` and rebuild.
Add new cards **only at the end** of a section's `cards` / `quiz` arrays, because progress is keyed by position.
Installing a newer APK over the old one keeps your progress.

## Moving progress
Use **Export progress** / **Import progress** at the bottom of the app (also on the web version).

# Missing Dot

An endless, minimalist brain-training puzzle game where players identify the missing dot in procedurally generated patterns.

## Build the Android APK & Play Store AAB

### Prerequisites
- Node.js (LTS)
- Android Studio

### Steps
1. Unzip this folder and open a terminal inside it.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Generate and open the Android project:
   ```bash
   npm run cap:add
   npm run cap:sync
   npm run cap:open
   ```
4. In Android Studio, go to **Build -> Generate Signed App Bundle / APK**:
   - Choose **Android App Bundle (.aab)** for Google Play Store upload.
   - Choose **APK (.apk)** for direct installs and GitHub Releases.
5. *(Optional)* Change `appId` in `capacitor.config.json` to your own unique package name (e.g., `com.yourname.missingdot`) before running `npm run cap:add`.

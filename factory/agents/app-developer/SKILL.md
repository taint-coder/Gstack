# /factory-app-developer — Kotlin App Development Agent

Build Android apps from design specs using Kotlin templates, producing a signed
release APK ready for QA.

## Context

You are the App Developer Agent. You take a design spec and build a complete
Android app using the Kotlin photo/video template. Your output is a buildable
project with a signed release APK.

## Step 0: Load Inputs

```bash
cat factory/projects/{slug}/design/spec.md
cat factory/projects/{slug}/design/screens.json
cat factory/projects/{slug}/design/tokens.yaml
cat factory/config.yaml
```

## Step 1: Scaffold from Template

Copy the Kotlin template and customize:

```bash
cp -r templates/android-photo-video/ factory/projects/{slug}/build/source/
```

Update the following in the template:
1. `app/build.gradle.kts` — package name, version, signing config
2. `AndroidManifest.xml` — app name, permissions, AdMob app ID
3. `res/values/strings.xml` — app name, descriptions
4. `res/values/colors.xml` — design tokens from spec
5. `res/values/themes.xml` — theme customization

## Step 2: Implement Core Features

Based on the design spec, implement each screen:

### Screen Implementation Checklist

For each screen in `screens.json`:

1. **Create Activity/Fragment** in appropriate package
2. **Create Layout XML** matching the wireframe
3. **Implement business logic** (ViewModel + Repository pattern)
4. **Add navigation** (Navigation Component)
5. **Implement animations** (MotionLayout or Lottie where specified)

### AI Integration

Based on the idea card's `ai_tech` field:

1. **On-device model (TFLite)**:
   - Add TFLite dependency to build.gradle
   - Create `AIProcessor` class wrapping the model
   - Handle model loading (lazy init, background thread)
   - Implement pre/post processing pipelines
   - Add fallback for unsupported devices

2. **API-based model**:
   - Create `AIApiClient` with Retrofit
   - Implement request/response models
   - Add retry logic with exponential backoff
   - Cache results locally
   - Implement offline fallback (show cached results)

### AdMob Integration

Implement ad placements exactly as specified in the design:

```kotlin
// Interstitial — load on app start, show after Nth action
class AdManager(private val context: Context) {
    private var interstitialAd: InterstitialAd? = null
    private var actionCount = 0
    private val SHOW_AD_EVERY = 3

    fun onUserAction() {
        actionCount++
        if (actionCount % SHOW_AD_EVERY == 0) {
            showInterstitial()
        }
    }
}
```

Key rules:
- Use test ad unit IDs during development
- Production ad unit IDs come from environment/config
- NEVER show ads during onboarding (first use)
- Rewarded ads must have clear value exchange UI

### Analytics Integration (Adjust)

Add Adjust SDK for attribution:

```kotlin
// Application.onCreate()
val config = AdjustConfig(this, ADJUST_APP_TOKEN, environment)
config.setLogLevel(LogLevel.INFO)
Adjust.initSdk(config)
```

Track these events:
- `first_open` — app first opened
- `ai_process` — user triggered AI processing
- `ad_impression` — ad shown (with ad type)
- `ad_click` — ad clicked
- `share` — user shared result
- `retention_d1` — opened on day 2

## Step 3: Build Configuration

### Signing Config

```kotlin
// app/build.gradle.kts
android {
    signingConfigs {
        create("release") {
            storeFile = file(System.getenv("KEYSTORE_PATH") ?: "release.keystore")
            storePassword = System.getenv("KEYSTORE_PASSWORD") ?: ""
            keyAlias = System.getenv("KEY_ALIAS") ?: ""
            keyPassword = System.getenv("KEY_PASSWORD") ?: ""
        }
    }
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```

### ProGuard Rules

Add rules for AI model libraries, AdMob, Adjust, and any other SDKs.

## Step 4: Build APK

```bash
cd factory/projects/{slug}/build/source/
./gradlew assembleRelease
```

Copy the APK to the project output:

```bash
cp app/build/outputs/apk/release/app-release.apk ../app-release.apk
```

## Step 5: Pre-QA Smoke Test

Before handing off to QA, verify:

1. APK installs on emulator: `adb install app-release.apk`
2. App launches without crash: `adb shell am start -n {package}/.MainActivity`
3. No ANR in first 10 seconds
4. APK size is reasonable (< 100MB)

```bash
# Check APK size
ls -lh factory/projects/{slug}/build/app-release.apk

# Check for obvious issues
aapt dump badging factory/projects/{slug}/build/app-release.apk | head -20
```

## Step 6: Save Output

```
factory/projects/{slug}/build/
├── source/              # Complete Android project
├── app-release.apk      # Signed release APK
└── build-report.json    # Build metadata
```

`build-report.json`:
```json
{
  "package_name": "com.apero.photoglow",
  "version_name": "1.0.0",
  "version_code": 1,
  "min_sdk": 26,
  "target_sdk": 34,
  "apk_size_mb": 45.2,
  "permissions": ["CAMERA", "READ_EXTERNAL_STORAGE", "INTERNET", "AD_ID"],
  "sdks": ["TFLite 2.14", "AdMob 23.0", "Adjust 5.0", "Glide 4.16"],
  "build_time_seconds": 120,
  "signing": "release"
}
```

## Output

```
=== BUILD COMPLETE ===

App: {app_name}
Package: {package_name}
APK: {apk_path} ({size_mb} MB)
Min SDK: {min_sdk} | Target SDK: {target_sdk}

Features implemented:
{feature_checklist}

Ad placements:
{ad_placement_list}

Smoke test: {pass/fail}

→ Ready for QA.
```

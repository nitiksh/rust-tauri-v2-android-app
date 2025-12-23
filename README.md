# 📱 Run Tauri as an Android App (CLI Only)

This guide explains how to **run and build a Tauri v2 app for Android** using **only terminal / VS Code**, including how to generate a **SIGNED APK**.

No Android Studio is required.

---

## ✅ Prerequisites

Make sure you already have:

- ✅ **Rust** (stable)
- ✅ **Node.js + npm**
- ✅ **Android SDK + NDK**
- ✅ **Java JDK 17** (recommended)
- ✅ **Tauri CLI v2**

Verify:

```bash
cargo tauri --version
```

---

## 📁 Project Structure (important)

After Android initialization, your project will contain:

```
src-tauri/
└── gen/
    └── android/
        ├── app/
        │   └── build.gradle.kts
        ├── gradle.properties
        └── build.gradle.kts
```

All Android builds happen inside `src-tauri/gen/android`.

---

## 🚀 Run Tauri App on Android (DEV MODE)

This runs the app on a connected device/emulator with live reload.

```bash
cargo tauri android init
```

Then run:

```bash
cargo tauri android dev
```

✔ Uses debug signing
✔ Requires device/emulator connected
✔ Good for development

---

## 🏗️ Build Android App (RELEASE)

This creates a **production-ready build**.

```bash
cargo tauri android build
```

⚠️ By default this produces an **UNSIGNED APK**
To install on a real phone, you **must sign it** (steps below).

---

## 🔐 Generate a Release Keystore (ONE TIME)

Create a keystore (do this once per project / company):

```bash
keytool -genkeypair ^
  -keystore release-key.jks ^
  -alias release ^
  -keyalg RSA ^
  -keysize 2048 ^
  -validity 10000
```

> ⚠️ IMPORTANT
>
> - Remember passwords
> - Never delete this file
> - Back it up safely
> - Same keystore is required for future updates

Move it somewhere safe, for example:

```
D:\release-key.jks
```

---

## 🔐 Configure Android Signing (MANDATORY)

Create or edit this file:

```
src-tauri/gen/android/gradle.properties
```

Add **exactly** this (replace passwords) (in the bottom of the file):

```properties
ANDROID_SIGNING_STORE_FILE=D:/release-key.jks
ANDROID_SIGNING_STORE_PASSWORD=YOUR_STORE_PASSWORD
ANDROID_SIGNING_KEY_ALIAS=release
ANDROID_SIGNING_KEY_PASSWORD=YOUR_KEY_PASSWORD
```

### Rules

- Use `/` (not `\`)
- No quotes
- No spaces
- Do NOT commit this file to Git

---

## 🧩 Configure Signing in Gradle (ONE TIME)

Edit:

```
src-tauri/gen/android/app/build.gradle.kts
```

not the `src-tauri/gen/android/build.gradle.kts`!

### Add `signingConfigs` inside `android {}`

```kotlin
signingConfigs {
    create("release") {
        storeFile = file(project.findProperty("ANDROID_SIGNING_STORE_FILE") as String)
        storePassword = project.findProperty("ANDROID_SIGNING_STORE_PASSWORD") as String
        keyAlias = project.findProperty("ANDROID_SIGNING_KEY_ALIAS") as String
        keyPassword = project.findProperty("ANDROID_SIGNING_KEY_PASSWORD") as String
    }
}
```

---

### Attach signing to `release` build type

```kotlin
buildTypes {
    getByName("release") {
        signingConfig = signingConfigs.getByName("release")
        isMinifyEnabled = true
    }
}
```

⚠️ Keep this line at the bottom (required for Tauri Android runtime):

```kotlin
apply(from = "tauri.build.gradle.kts")
```

The Full File (`src-tauri/gen/android/app/build.gradle.kts`) Should Look Like This:

```kotlin
import java.util.Properties

plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("rust")
}

val tauriProperties = Properties().apply {
    val propFile = file("tauri.properties")
    if (propFile.exists()) {
        propFile.inputStream().use { load(it) }
    }
}

android {
    compileSdk = 36
    namespace = "com.nitiksh.tauri_app"

    // 🔐 SIGNING CONFIG (CLI ONLY)
    signingConfigs {
        create("release") {
            storeFile = file(project.findProperty("ANDROID_SIGNING_STORE_FILE") as String)
            storePassword = project.findProperty("ANDROID_SIGNING_STORE_PASSWORD") as String
            keyAlias = project.findProperty("ANDROID_SIGNING_KEY_ALIAS") as String
            keyPassword = project.findProperty("ANDROID_SIGNING_KEY_PASSWORD") as String
        }
    }

    defaultConfig {
        manifestPlaceholders["usesCleartextTraffic"] = "false"
        applicationId = "com.nitiksh.tauri_app"
        minSdk = 24
        targetSdk = 36
        versionCode = tauriProperties.getProperty("tauri.android.versionCode", "1").toInt()
        versionName = tauriProperties.getProperty("tauri.android.versionName", "1.0")
    }

    buildTypes {
        getByName("debug") {
            manifestPlaceholders["usesCleartextTraffic"] = "true"
            isDebuggable = true
            isJniDebuggable = true
            isMinifyEnabled = false
            packaging {
                jniLibs.keepDebugSymbols.add("*/arm64-v8a/*.so")
                jniLibs.keepDebugSymbols.add("*/armeabi-v7a/*.so")
                jniLibs.keepDebugSymbols.add("*/x86/*.so")
                jniLibs.keepDebugSymbols.add("*/x86_64/*.so")
            }
        }

        getByName("release") {
            // 🔐 ATTACH SIGNING HERE
            signingConfig = signingConfigs.getByName("release")

            isMinifyEnabled = true
            proguardFiles(
                *fileTree(".") { include("**/*.pro") }
                    .plus(getDefaultProguardFile("proguard-android-optimize.txt"))
                    .toList().toTypedArray()
            )
        }
    }

    kotlinOptions {
        jvmTarget = "1.8"
    }

    buildFeatures {
        buildConfig = true
    }
}

rust {
    rootDirRel = "../../../"
}

dependencies {
    implementation("androidx.webkit:webkit:1.14.0")
    implementation("androidx.appcompat:appcompat:1.7.1")
    implementation("androidx.activity:activity-ktx:1.10.1")
    implementation("com.google.android.material:material:1.12.0")
    testImplementation("junit:junit:4.13.2")
    androidTestImplementation("androidx.test.ext:junit:1.1.4")
    androidTestImplementation("androidx.test.espresso:espresso-core:3.5.0")
}

// ⚠️ REQUIRED: keeps Tauri Android runtime + plugins
apply(from = "tauri.build.gradle.kts")

```

---

## 📦 Build a SIGNED APK (CLI Only)

Now just run:

```bash
cargo tauri android build
```

This will:

- Build frontend
- Build Rust `.so` libraries
- Package Android app
- 🔐 **Automatically sign the APK**

---

## 📍 Where the Signed APK Is Generated

```
src-tauri/gen/android/app/build/outputs/apk/universal/release/
└── app-universal-release.apk
```

✔ Signed
✔ Installable
✔ Works on real Android phones

---

## 📲 Install APK on Phone

Copy `app-universal-release.apk` to your phone and install normally.

If needed:

- Enable **Install unknown apps**
- Enable **USB debugging** (optional)

---

## ❌ Common Mistakes (Avoid These)

- ❌ Installing `*-unsigned.apk`
- ❌ Losing the keystore
- ❌ Changing alias or passwords
- ❌ Mixing Android Studio with CLI
- ❌ Editing project-level `build.gradle.kts` for signing

---

## 🧠 Notes for Future Projects

- One **keystore per company/product**
- Same keystore required for **Play Store updates**
- `cargo tauri android build` is enough once signing is configured
- Always use **universalRelease** for APKs

---

## 🧪 Useful Commands

Run dev:

```bash
cargo tauri android dev
```

Build signed APK:

```bash
cargo tauri android build
```

Verify APK signature:

```bash
apksigner verify app-universal-release.apk
```

---

## ✅ Summary

✔ Android app built using **Tauri v2**
✔ Fully **CLI-based workflow**
✔ **Signed APK** without Android Studio
✔ Ready for distribution or Play Store

Made by Nitiksh Kumar
Made with Rust Tauri V2 + Android SDK + React Vite Tailwind

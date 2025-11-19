# Building MBGram

## Prerequisites

Before building MBGram, ensure you have the following installed:

1. **Java Development Kit (JDK)**
   - JDK 8 or later (JDK 17 recommended)
   - Set `JAVA_HOME` environment variable

2. **Android SDK**
   - Android Studio Arctic Fox (2020.3.1) or later, OR
   - Android SDK Command Line Tools
   - Install Android SDK Platform 34
   - Install Android SDK Build-Tools 34.0.0 or later

3. **Git**
   - For cloning the repository

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/mauriliofilho/MBGram.git
cd MBGram
```

### 2. Configure Android SDK

If you're not using Android Studio, set the `ANDROID_HOME` environment variable:

**Linux/macOS:**
```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
```

**Windows:**
```cmd
set ANDROID_HOME=C:\Users\YourUsername\AppData\Local\Android\Sdk
set PATH=%PATH%;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools
```

### 3. Build the Project

#### Using Android Studio
1. Open Android Studio
2. Select "Open an Existing Project"
3. Navigate to the MBGram directory and select it
4. Wait for Gradle sync to complete
5. Build → Make Project (or press Ctrl+F9 / Cmd+F9)

#### Using Command Line

**Build Debug APK:**
```bash
./gradlew assembleDebug
```

**Build Release APK:**
```bash
./gradlew assembleRelease
```

**Install Debug APK on connected device:**
```bash
./gradlew installDebug
```

**Clean build:**
```bash
./gradlew clean
```

## Build Output

Built APK files will be located in:
- Debug: `app/build/outputs/apk/debug/app-debug.apk`
- Release: `app/build/outputs/apk/release/app-release.apk`

## Telegram Integration

Currently, this is a basic Android project structure. To integrate Telegram functionality:

1. Clone the official Telegram repository:
   ```bash
   git clone https://github.com/DrKLO/Telegram.git telegram-source
   ```

2. Follow the integration steps in [TELEGRAM_INTEGRATION.md](TELEGRAM_INTEGRATION.md)

## Troubleshooting

### Gradle Build Failed
- Ensure you have a stable internet connection for dependency downloads
- Clear Gradle cache: `./gradlew clean --refresh-dependencies`
- Delete `.gradle` folder and rebuild

### SDK Not Found
- Verify `ANDROID_HOME` is set correctly
- Check that SDK Platform 34 is installed
- Create or update `local.properties` file:
  ```
  sdk.dir=/path/to/your/android/sdk
  ```

### Gradle Version Issues
- The project uses Gradle 8.0
- If you encounter version issues, run: `./gradlew wrapper --gradle-version=8.0`

### JVM Version Issues
- Ensure JDK 8 or later is installed
- For Gradle 8.0, JDK 11 or later is recommended
- Check your Java version: `java -version`

## Project Structure

```
MBGram/
├── app/                    # Main application module
│   ├── src/
│   │   └── main/
│   │       ├── java/       # Java source files
│   │       ├── res/        # Resources (layouts, strings, etc.)
│   │       └── AndroidManifest.xml
│   ├── build.gradle        # App module build configuration
│   └── proguard-rules.pro  # ProGuard rules
├── gradle/                 # Gradle wrapper
├── build.gradle            # Root build configuration
├── settings.gradle         # Project settings
└── gradle.properties       # Gradle properties
```

## Next Steps

1. Review [TELEGRAM_INTEGRATION.md](TELEGRAM_INTEGRATION.md) for Telegram source integration
2. Set up code signing for release builds
3. Configure app icons and branding
4. Add iOS-style UI components and themes

## Support

For issues and questions:
- Check the [GitHub Issues](https://github.com/mauriliofilho/MBGram/issues)
- Refer to [Telegram Android documentation](https://github.com/DrKLO/Telegram)

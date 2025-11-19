# MBGram - Telegram Integration Guide

## Project Overview
MBGram is a Telegram client for Android with iOS-style interface. This project is based on the official Telegram Android source code.

## Telegram Source Repository
The official Telegram Android source code is maintained at:
- **Repository**: https://github.com/DrKLO/Telegram
- **License**: GPL v2 or later

## Integration Strategy

### Telegram Version to Clone
This project will integrate with the official Telegram Android codebase. The recommended approach is to:

1. **Fork/Clone the Telegram Repository**
   ```bash
   git clone https://github.com/DrKLO/Telegram.git
   ```

2. **Integration Steps**
   - Clone the Telegram source into a separate directory
   - Copy the necessary modules (TMessagesProj, etc.) into this project
   - Modify the package names and branding to MBGram
   - Apply iOS-style UI customizations
   - Maintain compatibility with Telegram's API

3. **Key Modules from Telegram**
   - `TMessagesProj` - Main Telegram application module
   - `TMessagesProj_App` - Application-specific code
   - Native libraries for encryption and media handling

### Current Project Structure
The basic Android Gradle project structure has been set up with:
- Root `build.gradle` with Android Gradle Plugin 8.1.0
- `settings.gradle` defining project modules
- `gradle.properties` with AndroidX configuration
- App module with basic MainActivity
- Gradle wrapper (version 8.0)

### Next Steps for Telegram Integration
1. Clone the official Telegram repository
2. Import the TMessagesProj module
3. Update package names from `org.telegram.messenger` to `com.mbgram.app`
4. Configure native libraries and dependencies
5. Apply iOS-style theming and customizations
6. Test build and functionality

## Build Configuration
- **Min SDK**: 21 (Android 5.0)
- **Target SDK**: 34 (Android 14)
- **Compile SDK**: 34
- **Gradle**: 8.0
- **Android Gradle Plugin**: 8.1.0

## Dependencies
Current basic dependencies include:
- AndroidX AppCompat
- Material Components
- ConstraintLayout

Additional Telegram-specific dependencies will be added during integration.

## License Considerations
Since this project is based on Telegram's source code (GPL v2), this project must also be:
- Open source
- Licensed under GPL v2 or compatible license
- Include proper attribution to the Telegram project

## Development Notes
- The project uses Java 8 compatibility
- AndroidX is enabled with Jetifier for backward compatibility
- ProGuard rules are configured for release builds

# MRE: EAS Build fails with "No matching variant" error on SDK 54

## Issue
EAS Build for Android fails during Gradle configuration with "No matching variant" errors for native modules.

## Error
```
Could not resolve project :react-native-gesture-handler.
> No matching variant of project :react-native-gesture-handler was found.
  The consumer was configured to find a library for use during runtime,
  preferably optimized for Android, as well as attribute
  'com.android.build.api.attributes.AgpVersionAttr' with value '8.11.0'...
  - No variants exist.
```

Same error occurs for:
- react-native-screens
- react-native-safe-area-context
- @sentry/react-native
- react-native-keychain
- @react-native-community/datetimepicker

## Steps to reproduce
1. Clone this repo
2. Run `npm install`
3. Run `eas build --profile preview --platform android --clear-cache`
4. Build fails during Gradle configure phase

## Environment
- Expo SDK: 54.0.32
- React Native: 0.81.5
- React: 19.1.0
- Gradle (EAS): 8.14.3
- AGP (EAS): 8.11.0

## Notes
- The same project with same dependencies built successfully on January 28, 2026
- Build started failing on January 29, 2026 without any code changes
- This suggests an EAS infrastructure change (possibly AGP version bump)

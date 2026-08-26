# Android Date Picker

A compact Android/Kotlin demonstration of opening a native date picker and displaying the selected calendar date.

## What it does

- Opens `DatePickerDialog` from a button.
- Defaults the dialog to the current date.
- Displays the chosen date in day/month/year format.

The layout includes an “age in minutes” result area, but the current source does not calculate or populate that value.

## Technology

- Kotlin
- Android Views with ConstraintLayout
- Android Gradle Plugin 8.8.2
- Minimum Android SDK 28; compile/target SDK 35

## Run and test

Open the project in Android Studio and run the `app` configuration on an emulator or device.

```bash
./gradlew test
```

On Windows, use `gradlew.bat test`. The sanitized project was verified with this task successfully.

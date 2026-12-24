<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.png">
    <img src="docs/images/banner-light.png" width="820" alt="Date Picker: A compact Android/Kotlin demonstration of opening a native date picker and displaying the selected calendar date.">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-3ddc84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Kotlin-7f52ff?logo=kotlin&logoColor=white" alt="Kotlin">
</p>

<p align="center">
  <a href="#see-it-in-action">See it in action</a> ·
  <a href="#main-features">Features</a> ·
  <a href="#build-and-run">Build and run</a>
</p>

A compact Android/Kotlin demonstration of opening a native date picker and displaying the selected calendar date.

## See it in action

<p align="center">
  <img src="docs/images/demo.webp" width="300" alt="Animated walkthrough of the screens shown below">
</p>

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/screenshots/empty.png" width="240" alt="Start: A single button opens the calendar."></td>
    <td align="center" width="33%"><img src="docs/screenshots/picked.png" width="240" alt="Pick a day: Android&#x27;s own date picker, opened on today&#x27;s date."></td>
    <td align="center" width="33%"><img src="docs/screenshots/result.png" width="240" alt="Done: The chosen date appears under the button."></td>
  </tr>
  <tr>
    <td align="center"><b>Start.</b> A single button opens the calendar.</td>
    <td align="center"><b>Pick a day.</b> Android&#x27;s own date picker, opened on today&#x27;s date.</td>
    <td align="center"><b>Done.</b> The chosen date appears under the button.</td>
  </tr>
</table>

<details>
<summary><b>About these pictures</b></summary>

- The pictures come from the real app, running on an Android emulator.

</details>

## Main features

- Opens `DatePickerDialog` from a button.
- Defaults the dialog to the current date.
- Displays the chosen date in day/month/year format.

The layout includes an “age in minutes” result area, but the current source does not calculate or populate that value.

## Build and run

Open the project in Android Studio and run the `app` configuration on an emulator or device.

```bash
./gradlew test
```

On Windows, use `gradlew.bat test`. The sanitized project was verified with this task successfully.

<details>
<summary><b>Technical notes</b></summary>

### Technology

- Kotlin
- Android Views with ConstraintLayout
- Android Gradle Plugin 8.8.2
- Minimum Android SDK 28; compile/target SDK 35

</details>

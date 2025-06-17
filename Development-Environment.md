### Requirements

- Flutter SDK installed ([Install Flutter](https://docs.flutter.dev/get-started/install))
- Dart (comes with Flutter)
- Android device or emulator

### Setup

```bash
flutter pub get
flutter build apk
```

Then install the APK on your device or run with:

```bash
flutter run
```

## TL;DR

>📌 Make sure to place the github_flutter package at the same level as gitdone
---
For this project to work correctly, the ```github_flutter``` package must be located at the same directory level as the ```gitdone``` project.

This is necessary because the project uses a relative path reference to the ```github_flutter package```. If the structure is incorrect, you may encounter build errors or missing package issues.

## 📁 Correct Directory Structure
```markdown
your-workspace/
├── github_flutter/      # Flutter package
└── gitdone/             # App depending on github_flutter
```

If you clone these projects separately, make sure to move them into the same parent directory before running ```flutter pub get```.
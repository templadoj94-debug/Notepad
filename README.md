# Notepad

A simple, clean notepad app built with [Flutter](https://flutter.dev).
Write notes, search them, and swipe to delete. Everything is saved on your
device, so your notes are still there next time you open the app.

## Features

- Create, edit, and delete notes
- Auto-save when you leave the editor (empty notes are discarded)
- Search by title or content
- Swipe left to delete, with an **Undo** option
- Notes sorted by most recently edited
- Local storage with `shared_preferences` (no account, no internet)
- Material 3 design with automatic light / dark mode

## Requirements

- Flutter 3.22 or newer (Dart 3.3+)
- An emulator, simulator, physical device, or Chrome for web

Check your setup with:

```bash
flutter doctor
```

## Getting started

This folder contains `lib/main.dart` and `pubspec.yaml`. Generate the
platform folders (Android, iOS, web, etc.) and run:

```bash
# 1. From inside the Notepad folder, generate platform files
flutter create .

# 2. Install dependencies
flutter pub get

# 3. Run the app
flutter run
```

> `flutter create .` will not overwrite your existing `lib/main.dart` or
> `pubspec.yaml`. If it adds a default `test/widget_test.dart`, delete it or
> update it, since it targets the default counter app.

### Build a release

```bash
flutter build apk          # Android APK
flutter build appbundle    # Android App Bundle (Play Store)
flutter build ios          # iOS (requires macOS + Xcode)
flutter build web          # Web
```

## Project structure

```text
Notepad/
├── lib/
│   └── main.dart      # Model, storage, notes list, and editor screens
├── pubspec.yaml       # Dependencies and app metadata
└── README.md
```

## How it works

| Part | Description |
| --- | --- |
| `Note` | Data model (id, title, body, updatedAt) with JSON conversion |
| `NoteStore` | `ChangeNotifier` that holds notes and saves them to local storage |
| `NotesPage` | Home screen: search bar, note list, swipe-to-delete, add button |
| `EditorPage` | Title and body editor that saves automatically on exit |

## Ideas for improvement

- Pin or favorite notes
- Note colors and labels
- Export / share a note as text
- Cloud sync (Firebase or Supabase)
- Switch storage to SQLite (`sqflite`) or Hive for large note collections

## License

MIT. Use it however you like.
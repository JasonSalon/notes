# CLAUDE.md - AI Assistant Guide for Notes App

This document provides comprehensive guidance for AI assistants working with this codebase.

## Project Overview

**Name**: Notes App
**Type**: Flutter mobile application
**Primary Language**: Dart
**SDK Version**: ^3.9.2
**Version**: 1.0.0+1

This is a cross-platform note-taking application built with Flutter that allows users to create, edit, and delete notes with optional reminder notifications. The app supports local data persistence using SQLite and scheduled notifications across multiple platforms.

## Codebase Structure

```
notes/
├── lib/
│   └── main.dart                    # Single-file application (all code)
├── test/
│   └── widget_test.dart             # Widget tests (outdated)
├── android/                         # Android-specific configuration
│   ├── app/
│   │   ├── build.gradle.kts         # App-level Gradle config
│   │   └── src/main/
│   │       └── AndroidManifest.xml  # Permissions & app config
│   └── build.gradle.kts             # Project-level Gradle config
├── ios/                             # iOS-specific configuration
├── linux/                           # Linux-specific configuration
├── macos/                           # macOS-specific configuration
├── windows/                         # Windows-specific configuration
├── web/                             # Web-specific configuration
├── pubspec.yaml                     # Dependencies and metadata
├── analysis_options.yaml            # Lint rules configuration
└── README.md                        # Basic project documentation
```

### Architecture Pattern

**Single-File Monolith**: The entire application is contained in `lib/main.dart` (~755 lines). This is suitable for the current scope but should be refactored into separate modules if the app grows.

## Key Components

### 1. Data Model (`Note` class)
- **Location**: lib/main.dart:39-79
- Represents a note with title, content, optional reminder, and timestamps
- Implements serialization methods: `toMap()` and `fromMap()`
- All timestamps stored as milliseconds since epoch

### 2. Database Layer (`DatabaseHelper` class)
- **Location**: lib/main.dart:82-159
- **Pattern**: Singleton
- **Database**: SQLite via `sqflite` package
- **Database Name**: `notes.db`
- **Schema**:
  ```sql
  CREATE TABLE notes(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    reminderDate INTEGER,
    createdAt INTEGER NOT NULL,
    updatedAt INTEGER NOT NULL
  )
  ```
- **CRUD Operations**:
  - `insertNote()` - Create new note
  - `getAllNotes()` - Retrieve all notes (sorted by updatedAt DESC)
  - `getNoteById()` - Get single note
  - `updateNote()` - Update existing note
  - `deleteNote()` - Delete note by ID

### 3. Notification Service (`NotificationService` class)
- **Location**: lib/main.dart:162-295
- **Pattern**: Singleton
- **Channels**: `notes_reminders` (Android)
- **Timezone**: Asia/Manila (hardcoded in main.dart:16)
- **Special Features**:
  - Dual notification strategy: system scheduling + timer-based fallback
  - Timer fallback for emulator/QEMU environments (< 24 hours only)
  - Automatic cancellation when notes are deleted/updated
- **Permissions Required**:
  - `SCHEDULE_EXACT_ALARM` (Android)
  - Notification permissions (iOS/Android)

### 4. UI Components
- **NotesHomePage** (lib/main.dart:298-523): Main screen with note list
- **AddEditNotePage** (lib/main.dart:526-755): Create/edit note form
- **MyApp** (lib/main.dart:21-36): Root application widget

## Technology Stack

### Core Dependencies
```yaml
flutter: sdk
flutter_local_notifications: ^17.2.3  # Local push notifications
timezone: ^0.9.4                      # Timezone handling
permission_handler: ^11.0.1           # Runtime permissions
sqflite: ^2.3.0                       # SQLite database
path: ^1.8.3                          # Path utilities
```

### Dev Dependencies
```yaml
flutter_test: sdk
flutter_lints: ^5.0.0                 # Recommended lints
```

### Platform Support
- Android (minSdk: dynamic, targetSdk: dynamic, Java 17)
- iOS
- Linux
- macOS
- Windows
- Web

## Development Workflows

### Setup and Installation
```bash
# Get dependencies
flutter pub get

# Run on connected device/emulator
flutter run

# Run on specific platform
flutter run -d android
flutter run -d ios
flutter run -d chrome
flutter run -d windows
flutter run -d macos
flutter run -d linux
```

### Building
```bash
# Debug build
flutter build apk --debug
flutter build ios --debug

# Release build
flutter build apk --release
flutter build ios --release
flutter build windows --release
flutter build macos --release
flutter build linux --release
flutter build web --release
```

### Testing
```bash
# Run all tests
flutter test

# Run specific test file
flutter test test/widget_test.dart

# Run with coverage
flutter test --coverage
```

**Note**: The current widget test (test/widget_test.dart) is outdated and tests a counter app that doesn't exist. It needs to be updated to test the actual notes functionality.

### Code Quality
```bash
# Analyze code
flutter analyze

# Format code
dart format .

# Check for outdated dependencies
flutter pub outdated
```

## Coding Conventions

### Dart Style Guide
- Follow [Effective Dart](https://dart.dev/guides/language/effective-dart)
- Use `flutter_lints` package recommendations
- Prefer `const` constructors where possible
- Use trailing commas for better formatting

### Naming Conventions
- Classes: `PascalCase` (e.g., `DatabaseHelper`)
- Variables/Methods: `camelCase` (e.g., `_loadNotes`)
- Private members: prefix with `_` (e.g., `_database`)
- Constants: `lowerCamelCase` or `SCREAMING_SNAKE_CASE` for compile-time constants

### Widget Conventions
- Use `const` constructors for stateless widgets when possible
- Prefer `StatefulWidget` for components with mutable state
- Extract complex widgets into separate classes
- Use `Key` parameters for widgets in lists

### State Management
- Currently using basic `setState()` for local state
- Singleton pattern for services (DatabaseHelper, NotificationService)
- No global state management library (Provider, Riverpod, Bloc, etc.)

### Error Handling
- Use try-catch blocks for async operations
- Display user-friendly error messages via `SnackBar`
- Log errors with `debugPrint()` for debugging
- Validate form inputs before submission

## Android-Specific Configuration

### Permissions (AndroidManifest.xml)
```xml
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
```

### Build Configuration
- **Namespace**: `com.example.notes_app`
- **Java Version**: 17 (source & target compatibility)
- **Kotlin JVM Target**: 17
- **Core Library Desugaring**: Enabled (for Java 8+ APIs on older Android)
- **Signing**: Debug keys for release builds (needs production signing config)

### Important TODOs
1. Update Application ID to a unique identifier (currently: `com.example.notes_app`)
2. Add proper release signing configuration
3. Configure ProGuard rules for release builds (if needed)

## Common Tasks for AI Assistants

### Adding a New Feature
1. **Assess Impact**: Determine if feature fits in main.dart or requires refactoring
2. **Update Model**: Modify `Note` class if data structure changes
3. **Update Database**: Add migration logic in `DatabaseHelper._onCreate()` or create migration
4. **Update UI**: Add/modify widgets in NotesHomePage or AddEditNotePage
5. **Test**: Update tests to cover new functionality
6. **Document**: Update this CLAUDE.md if architecture changes

### Refactoring Suggestions
The codebase would benefit from these improvements:
1. **Split main.dart** into separate files:
   ```
   lib/
   ├── main.dart
   ├── models/
   │   └── note.dart
   ├── services/
   │   ├── database_helper.dart
   │   └── notification_service.dart
   ├── screens/
   │   ├── notes_home_page.dart
   │   └── add_edit_note_page.dart
   └── widgets/
       └── note_list_item.dart
   ```
2. **Add state management**: Consider Provider or Riverpod
3. **Add repository pattern**: Abstract database operations
4. **Implement proper database migrations**: Version 1 only, no migration strategy yet
5. **Add integration tests**: Current tests are outdated
6. **Add CI/CD**: No GitHub Actions or CI setup currently

### Debugging Tips
1. **Database Issues**:
   - Check `getDatabasesPath()` location
   - Use `flutter pub run sqflite:ffi:test` for desktop testing
   - Clear app data to reset database
2. **Notification Issues**:
   - Verify permissions are granted
   - Check timezone initialization
   - Test on physical device (emulators have limited notification support)
   - Check timer fallback logs (search for "FALLBACK" in debug output)
3. **Build Issues**:
   - Run `flutter clean && flutter pub get`
   - Check Java/Kotlin version compatibility
   - Verify Android SDK is up to date

### Testing Notifications
- **Physical Device**: Full system notification support
- **Emulator/QEMU**: Limited support, timer fallback activates automatically
- **Fallback Strategy**: Reminders < 24 hours get in-app timer backup
- **Debug Logs**: Look for 📅, ⚠️, ❌, ⏱️, 🔔 emoji prefixes in logs

## Git Workflow

### Current Branch
- Working on: `claude/claude-md-mhyafk3xoiyafvtk-01LyggHRvGLJ7gcPf1vh6oKX`
- Main branch: Not specified (likely `main` or `master`)

### Commit Messages
- Use conventional commit format when possible
- Be descriptive and concise
- Reference issue numbers if applicable
- Examples:
  - `feat: add note search functionality`
  - `fix: resolve notification timezone issue`
  - `refactor: split main.dart into modules`
  - `docs: update CLAUDE.md with new architecture`

### Before Pushing
1. Run `flutter analyze` - ensure no warnings
2. Run `flutter test` - ensure tests pass (update tests first!)
3. Run `dart format .` - format code
4. Commit with descriptive message
5. Push to feature branch with: `git push -u origin <branch-name>`

## Security Considerations

### Current State
- No authentication/authorization
- Local-only data storage
- No data encryption at rest
- No network communication
- Debug signing for release builds

### Recommendations if Adding Network Features
1. Implement proper authentication (OAuth, JWT)
2. Use HTTPS for all network requests
3. Encrypt sensitive data at rest
4. Add ProGuard/R8 obfuscation for Android
5. Implement certificate pinning
6. Add input validation and sanitization
7. Follow OWASP Mobile Top 10 guidelines

## Accessibility

### Current Implementation
- Material Design 3 provides baseline accessibility
- Semantic widgets used (Card, ListTile, etc.)
- No explicit accessibility labels or hints

### Improvements Needed
1. Add `Semantics` widgets for screen readers
2. Ensure proper color contrast ratios
3. Support dynamic text scaling
4. Add keyboard navigation support (desktop)
5. Test with TalkBack (Android) and VoiceOver (iOS)

## Performance Considerations

### Database
- All queries are async (non-blocking)
- Notes sorted by `updatedAt DESC` (indexed primary key helps)
- No pagination (could be issue with 1000+ notes)

### UI
- ListView.builder used for efficient rendering
- No image caching needed (no images currently)
- Minimal rebuilds with proper state management

### Notifications
- In-memory timer map for fallback (cleared on app restart)
- System scheduling preferred over in-app timers
- Cancellation properly handled to avoid leaks

## Troubleshooting Common Issues

### "SCHEDULE_EXACT_ALARM permission denied"
- **Android 13+**: User must manually grant in Settings > Apps > Notes App > Alarms & reminders
- **Solution**: Request permission via `Permission.scheduleExactAlarm.request()`

### "Database is locked"
- **Cause**: Concurrent access without proper await
- **Solution**: Ensure all database calls use `await` and singleton pattern is maintained

### "Notification not showing"
- **Check**: Permissions granted
- **Check**: App not in battery optimization/doze mode
- **Check**: Notification channel created properly
- **Check**: Timezone set correctly
- **Test**: Use timer fallback for immediate testing

### "Widget tests failing"
- **Cause**: test/widget_test.dart tests non-existent counter app
- **Solution**: Rewrite tests for actual NotesApp functionality

## Future Enhancements to Consider

1. **Search & Filter**: Search notes by title/content, filter by date
2. **Categories/Tags**: Organize notes with labels
3. **Rich Text**: Markdown or WYSIWYG editor
4. **Attachments**: Images, files, voice notes
5. **Cloud Sync**: Firebase, Supabase, or custom backend
6. **Export/Import**: Backup as JSON/PDF
7. **Dark Mode**: Theme switching
8. **Multiple Reminders**: Recurring reminders, snooze
9. **Collaboration**: Share notes with others
10. **Encryption**: End-to-end encryption for sensitive notes

## AI Assistant Best Practices

When working with this codebase:

1. **Read First**: Always check current implementation before suggesting changes
2. **Test Changes**: Verify code compiles and runs before committing
3. **Maintain Style**: Follow existing conventions even if not perfect
4. **Update Tests**: Keep tests in sync with changes (or note they need updating)
5. **Document Changes**: Update this CLAUDE.md for architectural changes
6. **Consider Scale**: Current single-file approach may not scale - suggest refactoring when appropriate
7. **Platform Awareness**: Remember this is multi-platform - changes may affect all platforms
8. **User Experience**: Prioritize user feedback (SnackBars) and loading states
9. **Error Handling**: Never leave unhandled exceptions in async code
10. **Security**: Be cautious with permissions, data storage, and input validation

## Questions to Ask Before Major Changes

- Does this require database schema changes? (Need migration strategy)
- Will this work on all supported platforms? (Android, iOS, Web, Desktop)
- Does this require new permissions? (Update AndroidManifest.xml, Info.plist)
- Is the single-file architecture still appropriate? (Consider refactoring)
- Will this affect existing user data? (Data migration needed)
- Does this require new dependencies? (Check compatibility)
- Is this a breaking change? (Version bump needed)

---

**Last Updated**: 2025-11-14
**Codebase Version**: 1.0.0+1
**Generated By**: Claude AI Assistant

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Flutter application for D&D character sheets (ficha-dnd) that demonstrates equippable item slots for heroes. The app uses Firebase/Cloud Firestore for data persistence and displays hero information with equipment slots arranged around a character image.

## Development Commands

All Flutter commands should be run from the `/home/user/ficha-dnd/app` directory.

### Running the Application
```bash
cd /home/user/ficha-dnd/app
flutter run                    # Run on connected device/emulator
flutter run -d chrome          # Run on Chrome (web)
flutter run -d linux           # Run on Linux desktop
```

### Building
```bash
flutter build apk              # Build Android APK
flutter build appbundle        # Build Android App Bundle
flutter build ios              # Build iOS (requires macOS)
flutter build web              # Build for web
```

### Testing
```bash
flutter test                   # Run all tests
flutter test test/widget_test.dart  # Run specific test file
```

### Dependencies
```bash
flutter pub get                # Install/update dependencies
flutter pub upgrade            # Upgrade dependencies
```

### Useful Commands
```bash
flutter doctor                 # Check Flutter installation
flutter clean                  # Clean build artifacts
flutter analyze                # Run static analysis
```

## Architecture

### Firebase Integration

The app initializes Firebase on startup with async initialization in `main.dart`. The main widget waits for Firebase initialization using a `FutureBuilder` before showing the main app or displaying a progress screen.

**Firestore Structure:**
- Collection: `profiles/{documentId}/heros`
- The `ListHero` screen uses a hardcoded document ID: `1i6QzuvebV00jKhRxIY5`
- Heroes are stored as subcollections within user profiles

### Data Models (`lib/models/heros.dart`)

**HeroModel:**
- `name`: Hero character name
- `slots`: List of equipment slots

**Slots:**
- `slotType`: Type of equipment slot (e.g., "head", "torso", "legs")
- `showPosition`: Display position indicator
- `itemReference`: Reference to the equipped item

Both models include `fromJson` and `toJson` methods for Firestore serialization.

### Screen Architecture

**ListHero (`lib/screens/listHero.dart`):**
- Entry screen showing all heroes from Firestore
- Uses `FutureBuilder` with `QuerySnapshot<HeroModel>` to load heroes
- Implements Firestore type converters for automatic model serialization
- Each hero card displays an icon and hero name, tapping navigates to ViewHero

**ViewHero (`lib/screens/ViewHero.dart`):**
- Detail screen showing hero equipment layout
- Displays equipment slots arranged around a central hero image (`images/hero.png`)
- Layout: left column (Cabeça, Principal, Torco), center (hero image), right column (Colar, Secundária, Perna)
- Contains placeholder for hero backstory ("história do heroi")
- Shows inventory section at bottom

**Progress (`lib/components/progress.dart`):**
- Loading screen displayed during Firebase initialization

### UI/Navigation

- App enforces portrait orientation only (`DeviceOrientation.portraitUp/portraitDown`)
- Black accent color theme throughout
- Navigation uses standard `Navigator.push` with `MaterialPageRoute`

## Project Structure

```
app/
├── lib/
│   ├── main.dart              # App entry point, Firebase init
│   ├── models/
│   │   └── heros.dart         # HeroModel and Slots data models
│   ├── screens/
│   │   ├── listHero.dart      # Hero list screen
│   │   └── ViewHero.dart      # Hero detail screen
│   └── components/
│       └── progress.dart      # Loading component
├── images/
│   └── hero.png               # Character image asset
├── test/
│   └── widget_test.dart       # Widget tests
└── pubspec.yaml               # Dependencies and assets
```

## Key Dependencies

- `firebase_core: ^1.3.0` - Firebase initialization
- `cloud_firestore: ^2.3.0` - Firestore database integration
- `cupertino_icons: ^1.0.2` - iOS-style icons

## Important Notes

- **Dart SDK Version:** Uses Dart SDK `>=2.7.0 <3.0.0` (older version, pre-null safety)
- **Firebase Document ID:** The hardcoded document ID in `ListHero` should be parameterized for multi-user support
- **Asset Management:** Hero image is stored locally in `images/hero.png`, while list icons are loaded from external URL
- **Typo:** "Torco" should likely be "Torso" in ViewHero.dart:54

# Daily Routine Manager (DIYO)

A Flutter application for organizing daily activities with intelligent reminders and motivational quotes.

## Team Members

### Member 4 - API Integration & Utilities
- **Name:** Kebrom Kelelegn
- **ID:** 1127/15
- **Responsibilities:** 
  - Quote API integration (api_service.dart)
  - App constants management (constants.dart)
  - Helper functions and utilities (helpers.dart)
  - Project dependencies configuration (pubspec.yaml)

## Features

- Daily routine management with smart notifications
- Motivational quotes from Quotable API
- Category-based task organization
- Time-based greetings and formatting utilities
- Local database storage with SQLite
- Cross-platform support (Android & iOS)

## Getting Started

This project is a starting point for a Flutter application.

### Prerequisites
- Flutter SDK (>=3.1.0 <4.0.0)
- Dart SDK
- Android Studio / Xcode for mobile development

### Installation

1. Clone the repository
2. Run `flutter pub get` to install dependencies
3. Run `flutter run` to start the application

## API Integration

The app uses the following APIs:
- **Quotable API** (https://api.quotable.io) - For motivational and inspirational quotes
- **OpenWeatherMap API** (Optional) - For weather information

## Project Structure

```
lib/
├── services/
│   └── api_service.dart      # API integration layer
├── utils/
│   ├── constants.dart        # App-wide constants
│   └── helpers.dart          # Utility functions
└── ...
```

## Resources

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)
- [Flutter online documentation](https://docs.flutter.dev/)

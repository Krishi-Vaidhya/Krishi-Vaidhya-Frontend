# Krishi Vaidhya - Frontend

Flutter mobile application for the Krishi Vaidhya agricultural assistant.

## Features

- **AI Disease Diagnosis** - Camera capture or gallery upload, full AI analysis
- **Crop Calendar** - Weather-aware activity scheduler
- **Predictive Alerts** - Risk cards for disease outbreaks nearby
- **Community Forum** - Post, like, comment with other farmers
- **Agri Store Locator** - Find nearby fertilizer and seed shops
- **Fertilizer Calculator** - NPK to bag count calculator (fully offline)
- **Multi-language** - English, Hindi, Tamil, Telugu
- **Offline Mode** - Pre-loaded disease database + cached calendar
- **Dark/Light Theme**

## Tech Stack

- Flutter 3.27.2 / Dart 3.6.1
- Provider state management
- SharedPreferences for local storage
- HTTP client for backend API
- Camera + image_picker for image capture
- Geolocator for GPS
- Google Fonts
- TFLite (bundled model for offline fallback)

## Setup

### Prerequisites
- Flutter 3.27.2+
- Android Studio / Xcode for device builds

### Run

\\ash
git clone https://github.com/Krishi-Vaidhya/Krishi-Vaidhya-Frontend.git
cd Krishi-Vaidhya-Frontend
flutter pub get
flutter run
\
### Build APK

\\ash
flutter build apk --release
# Output: build/app/outputs/flutter-apk/app-release.apk
\
## Project Structure

\lib/
  main.dart               - App entry point, provider setup
  screens/                - 20 screen files
  services/               - API, auth, offline, weather services
  providers/              - Language, User, Theme, Connectivity
  models/                 - Data models
  widgets/                - Shared widgets
  utils/                  - Theme config and translations (4 languages)
assets/
  images/                 - Crop images
  model/                  - TFLite model + labels
  offline_data/           - Bundled disease database JSON
\
## Backend

The app connects to the Flask backend.  
See: [Krishi-Vaidhya-Backend](https://github.com/Krishi-Vaidhya/Krishi-Vaidhya-Backend)

Production URL is configured in \lib/services/api_service.dart\ and \lib/services/offline_service.dart\.

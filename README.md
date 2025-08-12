# Flutter BLoC Login + Picsum

## 📌 Features
- **Login Screen** with:
  - Email & password fields
  - Input validation:
    - Valid email format
    - Password must have at least 8 characters, one uppercase letter, one lowercase letter, one symbol, and one number
  - BLoC state management for form validation & submission
- **Navigation**: Successful login redirects to Home Screen
- **Home Screen**:
  - Fetches **10 random images** from [Picsum Photos API](https://picsum.photos/v2/list)
  - Displays images in a vertical list
  - Image width matches screen width, height adjusts based on aspect ratio
  - Title: Montserrat Semi-Bold, dark text
  - Description: Montserrat Regular, dark grey, max 2 lines

---

## 🛠️ Tech Stack
- **Flutter** (Dart)
- **BLoC** (`flutter_bloc` package)
- **HTTP** (`http` package)
- **Google Fonts** (`google_fonts` package)

---

## 🚀 Run Locally
### Prerequisites
- Flutter SDK installed ([Install Flutter](https://docs.flutter.dev/get-started/install))
- Emulator or physical device set up

### Steps
```bash
# Clone the repository
git clone <your-repo-url>
cd flutter_bloc_login_picsum_project

# Get dependencies
flutter pub get

# Run on your device/emulator
flutter run

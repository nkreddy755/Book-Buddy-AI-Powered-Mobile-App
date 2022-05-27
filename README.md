# 📚 Book Buddy - AI-Powered Mobile App

> Discover books, track your reading, and get AI-generated summaries of what readers think.

![Flutter](https://img.shields.io/badge/Flutter-3.0+-blue)
![Firebase](https://img.shields.io/badge/Firebase-Latest-orange)
![OpenAI](https://img.shields.io/badge/OpenAI-API-green)
![License](https://img.shields.io/badge/License-MIT-blue)

## 📖 Overview

**Book Buddy** is a full-featured mobile application built with Flutter that helps book enthusiasts discover, track, and discuss books. The app leverages:

- **Google Books API** - Search and access millions of books
- **OpenAI API** - Generate intelligent summaries and analyze sentiment of reviews
- **Firebase** - Secure authentication, real-time database, and user management
- **Flutter** - Cross-platform mobile development (iOS & Android)

## ✨ Key Features

### 🔍 Book Discovery
- Search millions of books using Google Books API
- View trending books based on community reviews
- Filter books by category, author, and publication date

### 📝 Review & Rating System
- Write detailed reviews and rate books
- One review per user per book (ensures fair ratings)
- View aggregated ratings and reviews

### 🤖 AI-Powered Intelligence
- **Smart Summaries**: OpenAI automatically summarizes reader reviews
- **Sentiment Analysis**: Detect whether reviews are positive, negative, or neutral
- **Book Recommendations**: Get AI-generated recommendations based on your favorites
- **Discussion Points**: Generate discussion topics for book clubs

### 🔐 Secure Authentication
- Firebase Authentication for secure login/signup
- Email verification
- Password reset functionality
- Session management

### 📚 Personal Library
- Mark books as favorites
- Track books you're currently reading
- Keep a list of completed books
- Access reading history

### ⚡ Real-Time Features
- Real-time database sync ensures up-to-date book information
- Live review updates
- Instant rating calculations

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Frontend** | Flutter, Dart |
| **Backend** | Firebase (Firestore, Realtime DB) |
| **Authentication** | Firebase Auth |
| **APIs** | Google Books API, OpenAI API |
| **State Management** | Provider |
| **Local Storage** | SharedPreferences, SQLite |
| **Data Parsing** | JSON Serializable |

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

### Required Software
- **Flutter SDK** (3.0 or higher)
  - [Download Flutter](https://flutter.dev/docs/get-started/install)
- **Dart SDK** (included with Flutter)
- **Git**
- **An IDE** (Android Studio, VS Code, or IntelliJ)

### Required Accounts & API Keys
1. **Firebase Account**
   - [Create Firebase Project](https://console.firebase.google.com/)
2. **Google Books API Key**
   - [Get API Key](https://console.cloud.google.com/)
   - Enable Books API in your Google Cloud project
3. **OpenAI API Key**
   - [Get OpenAI API Key](https://platform.openai.com/api-keys)
   - Ensure you have credits in your OpenAI account

### Device Requirements
- **Android**: API Level 21 or higher
- **iOS**: iOS 11 or higher

## 🚀 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/book_buddy.git
cd book_buddy
```

### Step 2: Set Up Flutter

```bash
# Check Flutter installation
flutter --version

# Get all dependencies
flutter pub get

# Upgrade packages (optional)
flutter pub upgrade
```

### Step 3: Configure Environment Variables

```bash
# Copy the example env file
cp .env.example .env

# Edit .env file with your API keys
nano .env
```

Add your API keys to the `.env` file:
```
GOOGLE_BOOKS_API_KEY=your_key_here
OPENAI_API_KEY=your_key_here
FIREBASE_PROJECT_ID=your_project_id
```

### Step 4: Firebase Setup

#### 4.1 Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create Project"
3. Enter project name: `book_buddy`
4. Enable Google Analytics (optional)
5. Create project

#### 4.2 Set Up Authentication

```bash
# Install FlutterFire CLI
dart pub global activate flutterfire_cli

# Configure Flutter with Firebase
flutterfire configure
```

When prompted:
- Select your Firebase project
- Select iOS and/or Android platforms
- Follow the interactive setup

#### 4.3 Update firebase_options.dart

After running `flutterfire configure`, update `lib/firebase_options.dart` with your Firebase credentials.

#### 4.4 Enable Authentication Methods

In Firebase Console:
1. Go to **Authentication** > **Sign-in method**
2. Enable **Email/Password** authentication

#### 4.5 Create Firestore Database

1. Go to **Firestore Database**
2. Click **Create database**
3. Start in **Test mode** (for development)
4. Choose your region
5. Create

#### 4.6 Set Firestore Security Rules

Go to **Firestore** > **Rules** and paste:

```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read/write their own documents
    match /users/{userId} {
      allow read, write: if request.auth.uid == userId;
    }
    
    // Anyone can read books, authenticated users can write reviews
    match /books/{document=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
    
    // Anyone can read reviews, authenticated users can add
    match /reviews/{document=**} {
      allow read: if true;
      allow create: if request.auth != null;
      allow update, delete: if request.auth.uid == resource.data.userId;
    }
  }
}
```

### Step 5: Configure Google Books API

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Navigate to **APIs & Services** > **Library**
4. Search for **Books API**
5. Click **Enable**
6. Go to **Credentials**
7. Create API Key (restrict to Android/iOS apps)
8. Copy the API key to `.env` file

### Step 6: Configure OpenAI API

1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Navigate to **API keys**
3. Create new secret key
4. Copy to `.env` file
5. Set up billing to ensure continuous service

## 📱 Running the App

### For Android

```bash
# List connected devices
flutter devices

# Run on specific device/emulator
flutter run -d <device_id>

# Or simply run on default device
flutter run

# Run in release mode (optimized)
flutter run --release
```

### For iOS

```bash
# First time setup
cd ios
pod install
cd ..

# Run the app
flutter run

# For specific device
flutter run -d <device_id>

# Build for release
flutter build ios --release
```

### For Web (optional)

```bash
flutter run -d chrome

# Build for web
flutter build web
```

## 🔑 Configuration Details

### Firebase Configuration File
The app uses `lib/firebase_options.dart` to manage Firebase settings. Update with your Firebase project credentials:

```dart
static const FirebaseOptions android = FirebaseOptions(
  apiKey: 'YOUR_ANDROID_API_KEY',
  appId: 'YOUR_ANDROID_APP_ID',
  messagingSenderId: 'YOUR_MESSAGING_SENDER_ID',
  projectId: 'YOUR_PROJECT_ID',
);
```

Get these values from:
1. Firebase Console > Project Settings
2. Download `google-services.json` (Android)
3. Download `GoogleService-Info.plist` (iOS)

### Environment Variables (.env)
The `.env` file is already in `.gitignore` for security. Create it locally:

```env
GOOGLE_BOOKS_API_KEY=sk-...
OPENAI_API_KEY=sk-...
FIREBASE_PROJECT_ID=book-buddy-xxxxx
```

## 📱 App Features Walkthrough

### 1. Authentication
- **Sign Up**: Create new account with display name, email, and password
- **Sign In**: Login with credentials
- **Password Reset**: Recover account access

### 2. Home Tab
- View trending books
- See AI-generated summaries
- Quick access to popular books

### 3. Search Tab
- Search 50 million+ books from Google Books
- View detailed book information
- Read and write reviews

### 4. Library Tab
- Personal book collection
- Reading lists (Reading, Completed, Favorites)
- Track reading progress

### 5. Reviews & Ratings
- Write detailed reviews
- Rate books (1-5 stars)
- View AI-summarized reviews from other users
- See sentiment analysis

## 🧪 Testing

### Unit Tests
```bash
flutter test
```

### Integration Tests
```bash
flutter test integration_test/
```

### Test Coverage
```bash
flutter test --coverage
lcov --list coverage/lcov.info
```

## 📦 Building for Release

### Android
```bash
# Build APK
flutter build apk --release

# Build App Bundle (for Google Play)
flutter build appbundle --release
```

### iOS
```bash
# Build iOS app
flutter build ios --release

# Create archive for App Store
flutter build ios --release

# Archive using Xcode
cd ios
xcodebuild -workspace Runner.xcworkspace -scheme Runner \
  -configuration Release -archivePath build/Runner.xcarchive -archive
```

## 🐛 Troubleshooting

### Common Issues

#### 1. **Firebase Configuration Error**
```bash
# Reconfigure Firebase
flutterfire configure --project=your-project-id

# Clear build cache
flutter clean
flutter pub get
```

#### 2. **API Key Issues**
- Check `.env` file exists in project root
- Verify API keys are correct
- Check API quotas in respective consoles

#### 3. **Build Errors on iOS**
```bash
cd ios
rm -rf Pods/ Podfile.lock
pod install
cd ..
flutter clean
flutter pub get
flutter run
```

#### 4. **Android Build Failures**
```bash
# Clean gradle cache
cd android
./gradlew clean
cd ..

flutter clean
flutter pub get
flutter run
```

#### 5. **Module Not Found Error**
```bash
# Run code generation
flutter pub run build_runner build --delete-conflicting-outputs

# Or watch mode
flutter pub run build_runner watch
```

## 📚 API Documentation

### Google Books API
- **Endpoint**: `https://www.googleapis.com/books/v1/volumes`
- **Documentation**: [Google Books API](https://developers.google.com/books)
- **Rate Limit**: 10,000 queries/day

### OpenAI API
- **Model**: `gpt-3.5-turbo`
- **Documentation**: [OpenAI API](https://platform.openai.com/docs)
- **Pricing**: Pay-as-you-go

### Firebase
- **Documentation**: [Firebase Docs](https://firebase.flutter.dev/)
- **Real-time Database**: For instant data sync
- **Firestore**: For structured data storage

## 🔒 Security Best Practices

1. **Never commit `.env` file** - It's in `.gitignore`
2. **API Keys in Flutter dartdefine** - Use for distribution
3. **Firebase Security Rules** - Implement at database level
4. **Rate Limiting** - Implement on backend for APIs
5. **Input Validation** - Validate all user inputs
6. **HTTPS Only** - Use secure connections

## 📊 Performance Optimization

- Lazy loading for book lists
- Image caching with `cached_network_image`
- Pagination for reviews
- Offline support with local database

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

## 📞 Support

For issues and questions:
- GitHub Issues: [Create Issue](https://github.com/yourusername/book_buddy/issues)
- Email: support@bookbuddy.app

## 🎯 Roadmap

- [ ] Social features (follow users, share reviews)
- [ ] Book club functionality
- [ ] Reading challenges
- [ ] Integration with Goodreads
- [ ] Audiobook support
- [ ] Dark mode enhancement
- [ ] Multi-language support
- [ ] Advanced recommendation algorithm

## 📈 Project Statistics

- **Lines of Code**: 2,500+
- **Screens**: 5+
- **APIs Integrated**: 3
- **Database Collections**: 5+
- **Supported Platforms**: iOS, Android, Web

## ✅ Checklist Before Deployment

- [ ] All API keys configured
- [ ] Firebase rules deployed
- [ ] App tested on actual devices
- [ ] Splash screen and branding complete
- [ ] Privacy policy created
- [ ] Terms of service created
- [ ] Error handling implemented
- [ ] Analytics configured

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- Firebase for backend services
- Google Books API team
- OpenAI for GPT models

---

**Made with ❤️ by Book Buddy Team**

⭐ If you found this helpful, please give it a star!

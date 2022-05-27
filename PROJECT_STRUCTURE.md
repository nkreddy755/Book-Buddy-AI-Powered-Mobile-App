# 📐 Book Buddy Project Structure & Architecture

This document explains the structure and architecture of the Book Buddy Flutter application.

## 🗂️ Directory Structure

```
book_buddy/
│
├── lib/                           # Main application code
│   ├── main.dart                 # Entry point and app configuration
│   ├── firebase_options.dart     # Firebase configuration
│   │
│   ├── screens/                  # UI Screens
│   │   ├── splash_screen.dart    # Splash/Loading screen
│   │   ├── login_screen.dart     # Authentication screen
│   │   ├── home_screen.dart      # Main app screen
│   │   ├── book_details_screen.dart   # (To be implemented)
│   │   └── profile_screen.dart   # (To be implemented)
│   │
│   ├── services/                 # Business Logic & API Integration
│   │   ├── auth_service.dart     # Firebase authentication
│   │   ├── book_service.dart     # Book data management & Google Books API
│   │   └── openai_service.dart   # AI features & OpenAI integration
│   │
│   ├── models/                   # Data models (JSON serializable)
│   │   ├── book.dart            # Book model
│   │   ├── review.dart          # Review model
│   │   ├── user.dart            # User model
│   │   └── book.g.dart          # Generated code (JSON serialization)
│   │
│   ├── widgets/                  # Reusable UI components
│   │   ├── book_card.dart       # (To be implemented)
│   │   ├── review_widget.dart   # (To be implemented)
│   │   └── rating_bar.dart      # (To be implemented)
│   │
│   └── utils/                    # Utility functions
│       ├── constants.dart        # (To be implemented)
│       ├── helpers.dart          # (To be implemented)
│       └── extensions.dart       # (To be implemented)
│
├── android/                      # Android native code
│   ├── app/
│   │   └── build.gradle         # Android build configuration
│   ├── gradle.properties        # Gradle properties
│   └── settings.gradle          # Gradle settings
│
├── ios/                         # iOS native code
│   ├── Runner/
│   │   ├── Info.plist          # iOS configuration
│   │   └── Assets.xcassets     # iOS assets
│   └── Podfile                 # CocoaPods dependencies
│
├── assets/                      # Static assets
│   ├── images/                 # App images
│   ├── icons/                  # App icons
│   └── fonts/                  # Custom fonts
│
├── test/                        # Unit and widget tests
│   ├── unit_test/
│   ├── widget_test/
│   └── integration_test/
│
├── .env.example                # Environment variables template
├── .gitignore                  # Git ignore file
├── pubspec.yaml                # Flutter dependencies
├── pubspec.lock                # Locked dependency versions
├── analysis_options.yaml       # Dart linting rules
├── README.md                   # Full documentation
├── SETUP_GUIDE.md             # Setup instructions
├── QUICKSTART.md              # Quick start guide
├── CONTRIBUTING.md            # Contribution guidelines
├── LICENSE                    # MIT License
└── PROJECT_STRUCTURE.md       # This file
```

## 🏗️ Architecture Overview

### Layered Architecture

The app follows a clean, layered architecture:

```
┌─────────────────────────────┐
│      UI Layer (Screens)      │  ← User Interface
├─────────────────────────────┤
│  State Management (Provider) │  ← State & Lifecycle
├─────────────────────────────┤
│    Business Logic (Services) │  ← Core Logic
├─────────────────────────────┤
│   Data Models & APIs         │  ← Data Layer
├─────────────────────────────┤
│  Firebase & External APIs    │  ← Backend & Integration
└─────────────────────────────┘
```

### Data Flow

```
User Interaction (UI)
         ↓
State Change (ChangeNotifier)
         ↓
Service Methods (AuthService, BookService)
         ↓
Firebase/API Calls
         ↓
Data Models (Book, Review, User)
         ↓
UI Rebuild with new data
```

## 📋 Core Components

### 1. **Services Layer** (`lib/services/`)

#### AuthService
- **Purpose**: Handle user authentication and profile management
- **Key Methods**:
  - `signUp()` - Create new user account
  - `signIn()` - Login with credentials
  - `signOut()` - Logout user
  - `resetPassword()` - Password recovery
- **State**: Current user data, loading state, error messages
- **Firebase Integration**: Firebase Auth, Firestore Users collection

#### BookService
- **Purpose**: Manage book data and user book lists
- **Key Methods**:
  - `searchBooks()` - Search via Google Books API
  - `getBookDetails()` - Fetch single book from Firestore
  - `getBookReviews()` - Get all reviews for a book
  - `addReview()` - Post new review (one per user per book)
  - `saveBookToList()` - Add book to user's collection
  - `getTrendingBooks()` - Get popular books
- **Firebase Integration**: Firestore Books and Reviews collections
- **External API**: Google Books API

#### OpenAIService
- **Purpose**: Generate AI-powered insights
- **Key Methods**:
  - `generateReviewSummary()` - Summarize review text
  - `analyzeSentiment()` - Determine review sentiment
  - `generateRecommendation()` - Suggest books
  - `generateDiscussionPoints()` - Create discussion topics
- **External API**: OpenAI GPT-3.5 API

### 2. **Models Layer** (`lib/models/`)

#### Book
```dart
Book {
  id,              // Firestore document ID
  title,           // Book title
  author,          // Author name
  description,     // Book description
  imageUrl,        // Cover image
  publishedDate,   // Publication date
  publisher,       // Publisher name
  pageCount,       // Number of pages
  categories,      // Genre/category list
  averageRating,   // Calculated from reviews
  totalReviews,    // Number of reviews
  googleBooksId    // Google Books API ID
}
```

#### Review
```dart
Review {
  id,             // Firestore document ID
  bookId,         // Reference to book
  userId,         // Reference to user
  userName,       // User's display name
  reviewText,     // Review content
  rating,         // 1-5 stars
  createdAt,      // Timestamp
  aiSummary,      // AI-generated summary
  sentiment,      // positive/negative/neutral
  helpfulCount,   // Helpful votes
  tags           // User-defined tags
}
```

#### User
```dart
User {
  id,             // Firebase Auth UID
  email,          // User email
  displayName,    // User's display name
  profileImageUrl,// Profile picture
  createdAt,      // Account creation date
  lastLoginAt,    // Last login timestamp
  favoriteBooks,  // List of book IDs
  readingBooks,   // Currently reading
  completedBooks, // Finished reading
  reviewCount,    // Total reviews written
  averageRating   // Average rating given
}
```

### 3. **Screens Layer** (`lib/screens/`)

#### SplashScreen
- Displays app branding
- Checks authentication status
- Navigates to login or home

#### LoginScreen
- Email/password authentication
- Sign up and sign in modes
- Password visibility toggle
- Error handling and validation

#### HomeScreen
- Bottom navigation (3 tabs)
- Tab 1: Trending books
- Tab 2: Search books
- Tab 3: User library
- User profile menu

## 🔄 State Management

### Provider Pattern
The app uses the `provider` package for state management:

```dart
// In main.dart
MultiProvider(
  providers: [
    ChangeNotifierProvider(create: (_) => AuthService()),
    ChangeNotifierProvider(create: (_) => BookService()),
  ],
  child: MyApp(),
)

// In widgets
Consumer<AuthService>(
  builder: (context, authService, _) {
    return Text(authService.currentUser?.displayName ?? 'Guest');
  },
)
```

### Service Lifecycle
- Services are singletons (created once, exist for app lifetime)
- `ChangeNotifier` automatically notifies listeners on state changes
- Widgets rebuild when `notifyListeners()` is called

## 🔐 Firebase Architecture

### Firestore Collections

```
/users/{userId}
  - email (string)
  - displayName (string)
  - createdAt (timestamp)
  - reviewCount (number)
  - favoriteBooks (array)

/books/{bookId}
  - title (string)
  - author (string)
  - imageUrl (string)
  - averageRating (number)
  - totalReviews (number)
  - googleBooksId (string)

/reviews/{reviewId}
  - bookId (reference)
  - userId (reference)
  - reviewText (string)
  - rating (number)
  - aiSummary (string)
  - sentiment (string)
  - createdAt (timestamp)

/userBooks/{docId}
  - userId (reference)
  - bookId (reference)
  - listType (string: 'reading', 'completed', 'favorites')
  - addedAt (timestamp)
```

### Security Rules
- Users can only modify their own documents
- Reviews are publicly readable
- One review per user per book enforced by app logic

## 🔌 API Integration

### Google Books API
- **Base URL**: `https://www.googleapis.com/books/v1/volumes`
- **Key Parameter**: `GOOGLE_BOOKS_API_KEY`
- **Used for**: Book search and discovery
- **Rate Limit**: 10,000 queries/day

### OpenAI API
- **Base URL**: `https://api.openai.com/v1/chat/completions`
- **Model**: `gpt-3.5-turbo`
- **Key Parameter**: `OPENAI_API_KEY`
- **Used for**: Review summarization, sentiment analysis
- **Pricing**: Pay-as-you-go

## 📦 Dependencies Overview

### Core Framework
- `flutter` - UI framework
- `provider` - State management

### Firebase
- `firebase_core` - Firebase initialization
- `firebase_auth` - Authentication
- `cloud_firestore` - Database
- `firebase_database` - Real-time DB (optional)

### External APIs
- `http` - HTTP requests
- `dio` - HTTP client with interceptors

### Data Processing
- `json_serializable` - JSON code generation
- `json_annotation` - JSON annotations

### Utilities
- `flutter_dotenv` - Environment variables
- `cached_network_image` - Image caching
- `intl` - Internationalization
- `uuid` - UUID generation
- `shared_preferences` - Local storage

## 🧪 Testing Strategy

### Unit Tests (`test/unit/`)
- Test individual service methods
- Mock Firebase calls
- Test data model serialization

### Widget Tests (`test/widget/`)
- Test individual screens
- Test UI logic and navigation
- Verify error handling UI

### Integration Tests (`test/integration/`)
- End-to-end user flows
- Test real Firebase integration
- Test API calls

## 🚀 Build & Release

### Development
```bash
flutter run -d emulator  # Debug mode
flutter run --release   # Release mode
```

### Release Build
```bash
# Android
flutter build apk --release
flutter build appbundle --release

# iOS
flutter build ios --release
```

## 📱 Platform-Specific Code

### Android
- `android/app/build.gradle` - Build configuration
- `android/app/src/main/AndroidManifest.xml` - Permissions
- `android/app/google-services.json` - Firebase config

### iOS
- `ios/Runner/Info.plist` - App configuration
- `ios/Podfile` - CocoaPods dependencies
- `ios/Runner/GoogleService-Info.plist` - Firebase config

## 🔄 Continuous Integration

Suggested CI/CD setup:
- GitHub Actions for automated testing
- Firebase Hosting for web deployment
- Google Play & App Store for app distribution

## 🎯 Future Architecture Improvements

- **Clean Architecture**: Separate domain, data, presentation layers
- **Repository Pattern**: Centralize data access
- **Dependency Injection**: Use GetIt for service locator
- **BLoC Pattern**: Replace Provider with BLoC
- **API Versioning**: Support multiple API versions
- **Offline Support**: Local database sync
- **Error Handling**: Centralized error management

## 📚 Code Style

- Follow Effective Dart conventions
- Use `dart format` for formatting
- Use `dart analyze` for linting
- Run `flutter test` before commits
- Document public APIs with comments

## 🔗 Related Documentation

- `README.md` - Complete feature documentation
- `SETUP_GUIDE.md` - Environment setup
- `CONTRIBUTING.md` - Development guidelines
- `QUICKSTART.md` - Quick start instructions

---

**Last Updated**: 2024
**Version**: 1.0.0
**Maintainers**: Book Buddy Team

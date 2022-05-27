# ⚡ Quick Start Guide - Book Buddy

Get Book Buddy running in 5 minutes!

## Prerequisites
- Flutter 3.0+
- Git
- Android emulator or iOS simulator (or physical device)
- API keys (see API Setup section)

## 🚀 5-Minute Setup

### 1. Clone & Install (2 min)
```bash
git clone https://github.com/yourusername/book_buddy.git
cd book_buddy
flutter pub get
```

### 2. Set Environment Variables (1 min)
```bash
cp .env.example .env
# Edit .env and add your API keys
# - GOOGLE_BOOKS_API_KEY
# - OPENAI_API_KEY
# - FIREBASE_PROJECT_ID (optional for basic testing)
```

### 3. Run the App (2 min)
```bash
flutter run
```

**That's it!** 🎉

## 🔑 Quick API Setup

### Google Books API
1. Go to [console.cloud.google.com](https://console.cloud.google.com/)
2. Create a new project
3. Search for "Books API" → Enable
4. Go to Credentials → Create API Key
5. Copy the key to `.env`

### OpenAI API
1. Go to [platform.openai.com](https://platform.openai.com/)
2. Sign up/login
3. Go to API keys → Create new secret key
4. Add payment method
5. Copy the key to `.env`

## 📱 Run Options

```bash
# Default (interactive device selection)
flutter run

# Specific device
flutter run -d <device-id>

# Release mode (faster, no debug messages)
flutter run --release

# Verbose (see detailed logs)
flutter run -v
```

## 🔥 Firebase Setup (Optional)

If you want to test full features including authentication:

1. Create project at [firebase.google.com](https://firebase.google.com/)
2. Run `flutterfire configure`
3. Enable Email/Password Authentication
4. Create Firestore Database
5. Update `.env` with Firebase credentials

## 🐛 Quick Troubleshooting

| Issue | Solution |
|-------|----------|
| Flutter not found | Add Flutter to PATH: `export PATH=$PATH:~/flutter/bin` |
| Build fails | Run `flutter clean && flutter pub get` |
| API key error | Check `.env` file exists in project root |
| Device not found | Run `flutter devices` and use correct device ID |
| iOS build fails | Run `cd ios && pod install && cd ..` |

## 📂 Project Structure

```
book_buddy/
├── lib/
│   ├── main.dart           # App entry point
│   ├── screens/            # UI screens
│   ├── services/           # Business logic & APIs
│   ├── models/             # Data models
│   └── widgets/            # Reusable widgets
├── pubspec.yaml            # Dependencies
├── .env                    # Your API keys (create from .env.example)
├── README.md               # Full documentation
├── SETUP_GUIDE.md          # Detailed setup instructions
└── LICENSE                 # MIT License
```

## ✨ Key Features to Try

1. **Sign Up** - Create an account with email
2. **Search Books** - Search for any book
3. **View Reviews** - See AI-generated summaries
4. **Rate & Review** - Add your own review
5. **Track Reading** - Save books to your library

## 📚 Read Full Documentation

For detailed instructions and advanced setup:
- **Setup Guide**: See `SETUP_GUIDE.md` for OS-specific instructions
- **Full Documentation**: See `README.md` for complete feature list and API docs
- **Contributing**: See `CONTRIBUTING.md` to contribute to the project

## 🆘 Need Help?

1. Check `SETUP_GUIDE.md` for detailed troubleshooting
2. See the full `README.md` for comprehensive documentation
3. Open an issue on GitHub with details about your problem

## 📊 Project Stats

- **Framework**: Flutter 3.0+
- **Language**: Dart
- **Database**: Firebase Firestore & Realtime DB
- **APIs**: Google Books, OpenAI
- **Lines of Code**: 2500+
- **Platforms**: iOS, Android, Web

## 🎯 Next Steps

After running the app:

1. **Customize Theme** - Edit colors in `lib/main.dart`
2. **Add More Features** - Create new screens in `lib/screens/`
3. **Deploy to Firebase** - Host backend on Firebase
4. **Publish to App Stores** - Release on Google Play & App Store

## 💡 Tips

- Use `flutter run -d chrome` for web development
- Use `flutter test` to run unit tests
- Use `flutter doctor` to check your Flutter setup
- Use `dart analyze` to lint your code
- Use `dart format` to auto-format your code

---

**Stuck?** Jump to the `SETUP_GUIDE.md` for your operating system!

**Ready to code?** Check out the full `README.md` and start building! 🚀

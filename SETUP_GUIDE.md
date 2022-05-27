# 🚀 Complete Setup Guide for Book Buddy

This guide provides step-by-step instructions to set up and run Book Buddy on Windows, macOS, and Linux.

## Table of Contents
1. [Windows Setup](#windows-setup)
2. [macOS Setup](#macos-setup)
3. [Linux Setup](#linux-setup)
4. [API Configuration](#api-configuration)
5. [Firebase Setup](#firebase-setup)
6. [Running the App](#running-the-app)
7. [Troubleshooting](#troubleshooting)

---

## 💻 Windows Setup

### Prerequisites Check
```cmd
# Check if Git is installed
git --version

# Check if you have Java installed (for Android)
java -version
```

### Step 1: Install Flutter

1. **Download Flutter SDK**
   - Visit [flutter.dev/docs/get-started/install/windows](https://flutter.dev/docs/get-started/install/windows)
   - Download the latest stable version
   - Extract to a folder (e.g., `C:\src\flutter`)

2. **Add Flutter to PATH**
   - Open Environment Variables:
     - Right-click **This PC** or **My Computer** → Properties
     - Click **Advanced system settings**
     - Click **Environment Variables**
   - Under "User variables", click **New**
     - Variable name: `FLUTTER_HOME`
     - Variable value: `C:\src\flutter`
   - Edit **Path** variable and add: `C:\src\flutter\bin`

3. **Verify Installation**
   ```cmd
   flutter --version
   flutter doctor
   ```

### Step 2: Install Android Studio

1. Download from [developer.android.com](https://developer.android.com/studio)
2. Run the installer
3. Follow setup wizard
4. Install Android SDK (API 21+)
5. Accept licenses:
   ```cmd
   flutter doctor --android-licenses
   ```

### Step 3: Install IDE

**Option A: Android Studio**
```cmd
# Install Dart plugin in Android Studio
# Plugins → Browse repositories → Dart → Install
# Plugins → Browse repositories → Flutter → Install
```

**Option B: Visual Studio Code**
```cmd
# Download from code.visualstudio.com
# Install extensions: Flutter, Dart, Firebase
```

### Step 4: Clone & Setup Project

```cmd
# Clone repository
git clone https://github.com/yourusername/book_buddy.git
cd book_buddy

# Get dependencies
flutter pub get

# Run code generator
flutter pub run build_runner build --delete-conflicting-outputs
```

### Step 5: Configure Environment

```cmd
# Copy environment template
copy .env.example .env

# Edit .env with Notepad
notepad .env
```

Add your API keys:
```
GOOGLE_BOOKS_API_KEY=your_key
OPENAI_API_KEY=your_key
FIREBASE_PROJECT_ID=your_project_id
```

### Step 6: Run on Emulator/Device

```cmd
# List available devices
flutter devices

# Create Android Virtual Device (AVD) if needed
# Open Android Studio → Virtual Device Manager → Create Virtual Device

# Run app
flutter run

# Run on specific device
flutter run -d emulator-5554
```

---

## 🍎 macOS Setup

### Prerequisites
```bash
# Check existing tools
git --version
which python3
```

### Step 1: Install Xcode

```bash
# Install Xcode from App Store
open "macappstore://apps.apple.com/app/xcode/id497799835"

# Or use command line
xcode-select --install

# Accept license
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -license accept
```

### Step 2: Install Flutter

```bash
# Download and setup
cd ~/development
git clone https://github.com/flutter/flutter.git -b stable
export PATH="$PATH:~/development/flutter/bin"

# Make permanent by adding to ~/.zshrc or ~/.bash_profile
echo 'export PATH="$PATH:$HOME/development/flutter/bin"' >> ~/.zshrc

# Reload shell
source ~/.zshrc

# Verify
flutter --version
flutter doctor
```

### Step 3: Install CocoaPods

```bash
# Install Ruby (if needed)
brew install ruby

# Install CocoaPods
sudo gem install cocoapods

# Verify
pod --version
```

### Step 4: Set Up Android (Optional for testing)

```bash
# Install Android Studio
brew install android-studio

# Accept Android licenses
flutter doctor --android-licenses
```

### Step 5: Clone & Setup Project

```bash
# Clone repository
git clone https://github.com/yourusername/book_buddy.git
cd book_buddy

# Get dependencies
flutter pub get

# Generate code
flutter pub run build_runner build --delete-conflicting-outputs
```

### Step 6: Configure Environment

```bash
# Copy environment file
cp .env.example .env

# Edit with nano
nano .env

# Or use your preferred editor
open -a TextEdit .env
```

### Step 7: Run on iOS Simulator

```bash
# Start iOS Simulator
open -a Simulator

# Run app
flutter run

# Run with specific iPhone
flutter run -d "iPhone 14"

# List available iOS simulators
xcrun simctl list devices
```

### Step 8: Run on Physical iOS Device

```bash
# Install ios app
flutter install -d <device-id>

# Or run directly
flutter run -d <device-udid>

# Get device ID
flutter devices
```

---

## 🐧 Linux Setup

### Prerequisites

```bash
# Update system
sudo apt update && sudo apt upgrade

# Install required packages
sudo apt install curl git unzip xz-utils zip libglu1-mesa
```

### Step 1: Install Flutter

```bash
# Create development directory
mkdir -p ~/development
cd ~/development

# Download Flutter
git clone https://github.com/flutter/flutter.git -b stable

# Add to PATH
echo 'export PATH="$PATH:$HOME/development/flutter/bin"' >> ~/.bashrc
source ~/.bashrc

# Verify
flutter --version
flutter doctor
```

### Step 2: Install Android Tools

```bash
# Install Java
sudo apt install openjdk-11-jdk

# Set JAVA_HOME
echo 'export JAVA_HOME=/usr/lib/jvm/openjdk-11-jdk-amd64' >> ~/.bashrc

# Download Android SDK
mkdir -p ~/Android/Sdk
cd ~/Android/Sdk

# Download cmdline-tools from Android developer website manually
# Or use:
wget https://dl.google.com/android/repository/commandlinetools-linux-9477386_latest.zip
unzip commandlinetools-linux-*.zip

# Configure environment
echo 'export ANDROID_SDK_ROOT=$HOME/Android/Sdk' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_SDK_ROOT/cmdline-tools/latest/bin' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_SDK_ROOT/platform-tools' >> ~/.bashrc
source ~/.bashrc

# Accept Android licenses
flutter doctor --android-licenses
```

### Step 3: Install IDE

**Option A: Android Studio**
```bash
sudo snap install android-studio --classic

# First run takes time
android-studio
```

**Option B: Visual Studio Code**
```bash
sudo snap install --classic code

# Install extensions
code --install-extension Dart-Code.dart-code
code --install-extension Dart-Code.flutter
```

### Step 4: Clone & Setup Project

```bash
# Clone repository
git clone https://github.com/yourusername/book_buddy.git
cd book_buddy

# Get dependencies
flutter pub get

# Generate code
flutter pub run build_runner build --delete-conflicting-outputs
```

### Step 5: Configure Environment

```bash
# Copy environment file
cp .env.example .env

# Edit with nano or vim
nano .env

# Add your API keys
```

### Step 6: Run App

```bash
# List available devices
flutter devices

# Run on Android emulator
flutter run

# Run on specific device
flutter run -d <device-id>

# Create virtual device if needed
# Use Android Studio AVD Manager
```

---

## 🔑 API Configuration

### Google Books API Setup

1. **Create Google Cloud Project**
   ```
   1. Go to console.cloud.google.com
   2. Create new project → Name: "Book Buddy"
   3. Wait for project creation
   ```

2. **Enable Books API**
   ```
   1. Search for "Books API"
   2. Click "Enable"
   3. Wait for enabling to complete
   ```

3. **Create API Key**
   ```
   1. Go to Credentials → Create Credentials
   2. Choose "API Key"
   3. Restrict to "Android apps" and "iOS apps"
   4. Copy the key
   ```

4. **Update .env**
   ```
   GOOGLE_BOOKS_API_KEY=your_copied_key
   ```

### OpenAI API Setup

1. **Create OpenAI Account**
   - Go to platform.openai.com
   - Sign up/login
   - Go to API keys

2. **Create API Key**
   - Click "Create new secret key"
   - Copy the key immediately (won't show again)

3. **Set Up Billing**
   - Add payment method
   - Set usage limits for safety

4. **Update .env**
   ```
   OPENAI_API_KEY=your_copied_key
   ```

---

## 🔥 Firebase Setup

### Step 1: Create Firebase Project

```
1. Go to console.firebase.google.com
2. Click "Add project"
3. Enter name: "Book Buddy"
4. Disable Google Analytics (optional)
5. Create project and wait
```

### Step 2: Register Apps

**Android:**
```
1. From Firebase Console, click "Add app"
2. Select Android
3. Enter package name: com.example.book_buddy
4. Download google-services.json
5. Place in android/app/
```

**iOS:**
```
1. From Firebase Console, click "Add app"
2. Select iOS
3. Enter bundle ID: com.example.bookbuddy
4. Download GoogleService-Info.plist
5. Place in ios/Runner/
6. In Xcode, drag file to target
```

### Step 3: Set Up Authentication

```
1. Go to Authentication → Sign-in method
2. Enable "Email/Password"
3. Save
```

### Step 4: Create Firestore Database

```
1. Go to Firestore Database
2. Click "Create database"
3. Start in Test mode
4. Select region (us-central1 recommended)
5. Create
```

### Step 5: Apply Security Rules

```
1. Go to Rules tab
2. Replace with rules from README.md
3. Publish
```

### Step 6: Run FlutterFire CLI

```bash
# Install FlutterFire
dart pub global activate flutterfire_cli

# Configure
flutterfire configure

# Select:
# - Your Firebase project
# - iOS: Yes (if developing for iOS)
# - Android: Yes (if developing for Android)
# - Web: No (unless developing for web)
```

---

## ▶️ Running the App

### First Time Run

```bash
# All platforms
cd /path/to/book_buddy

# Get dependencies (if not done)
flutter pub get

# Check setup
flutter doctor

# Run (will prompt to select device)
flutter run
```

### Run on Specific Device

```bash
# List devices
flutter devices

# Run on specific device
flutter run -d <device-id>

# Example
flutter run -d "5203df7e8be3a4ec"
```

### Release Build

```bash
# Android APK
flutter build apk --release

# Android App Bundle
flutter build appbundle --release

# iOS Archive
flutter build ios --release
```

---

## 🐛 Troubleshooting

### Flutter Not Found

```bash
# Verify PATH
echo $PATH

# Add Flutter to PATH (if not there)
export PATH="$PATH:~/development/flutter/bin"

# Make permanent (macOS/Linux)
nano ~/.bashrc  # or ~/.zshrc
# Add: export PATH="$PATH:~/development/flutter/bin"
```

### Build Runner Not Working

```bash
# Clear build cache
flutter clean

# Run build runner with delete
flutter pub run build_runner build --delete-conflicting-outputs

# Or watch mode
flutter pub run build_runner watch
```

### Firebase Configuration Error

```bash
# Reconfigure Firebase
flutterfire configure --project=your-project-id

# Or force delete and reconfigure
rm -rf lib/firebase_options.dart
flutterfire configure
```

### API Key Not Found

```bash
# Check .env file exists
ls -la .env

# Verify contents
cat .env

# Make sure .env is in root directory, not subdirectory
```

### iOS Build Issues

```bash
# Clean and rebuild
cd ios
rm -rf Pods Podfile.lock .symlinks/ Flutter/Flutter.framework Flutter/Flutter.podspec
cd ..
flutter clean
flutter pub get
flutter run
```

### Android Build Issues

```bash
# Clean Gradle cache
cd android
./gradlew clean
cd ..

# Clean Flutter
flutter clean

# Rebuild
flutter pub get
flutter run
```

### Emulator Not Starting

```bash
# List available emulators
emulator -list-avds

# Start emulator
emulator -avd Pixel_5

# Or restart ADB
adb kill-server
adb start-server
```

### Port Already in Use

```bash
# Kill existing Flutter process
lsof -i :8080
kill -9 <PID>

# Or run on different port
flutter run --host=127.0.0.1 --port=8888
```

---

## ✅ Verification Checklist

After setup, verify everything works:

- [ ] `flutter --version` shows version 3.0+
- [ ] `flutter doctor` shows no major issues
- [ ] `.env` file exists in project root
- [ ] API keys are added to `.env`
- [ ] Firebase project is created
- [ ] Firestore database is created
- [ ] Authentication is enabled
- [ ] Device/emulator is connected
- [ ] `flutter run` launches app successfully
- [ ] Can sign up with new email
- [ ] Can sign in with credentials
- [ ] Can search for books
- [ ] Can view book details

---

## 📞 Getting Help

If you encounter issues:

1. **Check logs**: `flutter run -v` (verbose)
2. **Check Flutter health**: `flutter doctor -v`
3. **Search issues**: [GitHub Issues](https://github.com/yourusername/book_buddy/issues)
4. **Check Firebase Console** for errors
5. **Review API quotas** in Google Cloud Console

---

## 🎉 Next Steps

After successful setup:
1. Explore the app features
2. Customize the theme in main.dart
3. Add more screens as needed
4. Deploy to Firebase
5. Publish to app stores

Enjoy using Book Buddy! 📚✨

# 📚 Book Sharing Community App

## 📱 Project Overview
Complete Android Studio project for Mobile Application Development Exam - Question 2 [CLO2 – 15 Marks]

**Developer:** RANA MUHAMMAD AWAIS  
**Email:** rana.16241.ac@iqra.edu.pk

## 🔥 Technology Stack
- **Platform:** Android Studio
- **Language:** Java
- **Database:** Firebase Realtime Database (SDK v21.3.0)
- **UI Components:** Material Design, RecyclerView, CardView, Bottom Navigation, FAB

## ✨ Features

### 1️⃣ Home Screen (Bottom Navigation - Section 1)
- Display list of available books using RecyclerView
- Each book shown in CardView with:
  - Book Title
  - Author Name
  - Description
  - Book Image (loaded from URL)
- Real-time updates from Firebase

### 2️⃣ Upload Book Screen (Bottom Navigation - Section 2)
- Input fields for:
  - Book Title
  - Author Name
  - Description
  - Image URL
- Upload button with validation
- Saves to Firebase Realtime Database
- Auto-redirect to Home Screen after upload

### 3️⃣ About Screen (Bottom Navigation - Section 3)
- App purpose and description
- Developer information
- Clean CardView layout

### ➕ Floating Action Button (FAB)
- Quick access to Upload Book Screen
- Independent of Bottom Navigation

## 🗄️ Firebase Structure
```
books/
  ├── bookId1/
  │   ├── title: "Book Title"
  │   ├── author: "Author Name"
  │   ├── description: "Book Description"
  │   └── imageUrl: "https://..."
  ├── bookId2/
  └── ...
```

## 🚀 Setup Instructions

### Prerequisites
1. Android Studio (Latest version recommended)
2. Java JDK 8 or higher
3. Firebase account

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rana16241-ac/Rana-BookSharingCommunityApp.git
   ```

2. **Open in Android Studio:**
   - Open Android Studio
   - Select "Open an existing project"
   - Navigate to the cloned directory

3. **Firebase Setup:**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Create a new project or use existing one
   - Add Android app with package name: `com.rana.booksharingcommunity`
   - Download `google-services.json`
   - Place it in `app/` directory
   - Enable Firebase Realtime Database in Firebase Console
   - Set Database Rules to test mode:
     ```json
     {
       "rules": {
         ".read": true,
         ".write": true
       }
     }
     ```

4. **Sync Gradle:**
   - Click "Sync Now" when prompted
   - Wait for Gradle sync to complete

5. **Run the App:**
   - Connect Android device or start emulator
   - Click Run button (Green play icon)

## 📦 Project Structure
```
app/
├── src/main/
│   ├── java/com/rana/booksharingcommunity/
│   │   ├── MainActivity.java
│   │   ├── models/
│   │   │   └── BookModel.java
│   │   ├── adapters/
│   │   │   └── BookAdapter.java
│   │   └── fragments/
│   │       ├── HomeFragment.java
│   │       ├── UploadFragment.java
│   │       └── AboutFragment.java
│   ├── res/
│   │   ├── layout/
│   │   ├── drawable/
│   │   ├── values/
│   │   └── menu/
│   └── AndroidManifest.xml
├── google-services.json
└── build.gradle
```

## 🎯 Exam Requirements Checklist
- ✅ Bottom Navigation with 3 tabs (Home, Upload, About)
- ✅ RecyclerView with CardView for book list
- ✅ Firebase Realtime Database integration (SDK v21.3.0)
- ✅ Upload functionality with validation
- ✅ Real-time data updates
- ✅ Floating Action Button (FAB)
- ✅ Material Design components
- ✅ Proper architecture (Activities, Fragments, Adapters, Models)
- ✅ Clean and professional UI
- ✅ Meaningful comments for exam understanding

## 📸 Screenshots
(Add screenshots of your running app here)

## 🔧 Troubleshooting

### Common Issues:

1. **Firebase not connecting:**
   - Ensure `google-services.json` is in `app/` directory
   - Check package name matches in Firebase Console
   - Verify internet permission in AndroidManifest.xml

2. **Gradle sync failed:**
   - Check internet connection
   - Update Android Studio to latest version
   - Invalidate caches: File → Invalidate Caches / Restart

3. **App crashes on launch:**
   - Check Firebase Database rules are set to test mode
   - Verify all dependencies are properly synced
   - Check Logcat for error messages

## 📝 Notes
- This project uses Firebase SDK version 21.3.0 as required
- All code includes comments for exam understanding
- Follows Android best practices and Material Design guidelines
- Ready for exam submission and demonstration

## 📄 License
This project is created for educational purposes as part of Mobile Application Development course.

## 👨‍💻 Developer
**RANA MUHAMMAD AWAIS**  
Iqra University  
rana.16241.ac@iqra.edu.pk

---
*Created for Mobile Application Development Exam - Question 2 [CLO2 – 15 Marks]*

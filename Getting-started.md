Getting Started
This project is an Android app built with Kotlin and Firebase. The app is organized as a single Android application module under app/.

Prerequisites
Android Studio
Android SDK for the project’s compile target
Java 11-compatible toolchain
Firebase project
Google Services config file (google-services.json)
Clone and open the project
bash
git clone https://github.com/randygraham93561-star/Teams.git
cd Teams
Open the project in Android Studio and let Gradle sync.

Required Firebase configuration
Create or select a Firebase project in the Firebase Console.
Add an Android app using the package name: com.example.teams
Download google-services.json
Place it in: app/google-services.json
Enable Firebase services
Make sure the following are enabled:

Firebase Authentication
Cloud Firestore
Firebase Cloud Messaging
Build the app
From Android Studio:

Sync Gradle
Run the app configuration
Choose a connected device or emulator
Or from the terminal:

bash
./gradlew assembleDebug
Notes
The app uses Android Navigation and fragments extensively.
Most state and repository logic is in FirestoreRepository.kt.
User access is driven by role metadata and organization/team IDs in Firestore.

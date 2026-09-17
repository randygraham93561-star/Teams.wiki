Firebase Setup
This app depends on Firebase for authentication, Firestore storage, and messaging.

1. Create a Firebase project
In Firebase Console:

Create a new Firebase project or use an existing one
Add an Android app with package name: com.example.teams
2. Download config
After registering the app, download:

google-services.json
Place it in:

Text
app/google-services.json
3. Enable Firebase services
Enable these services:

Authentication
Use Firebase Authentication with the sign-in methods your app requires.

Firestore
Create a Firestore database and configure rules for the app’s collections:

users
teams
players
organizations
seasons
games
schedule
attendance
messages
team_posts
Cloud Messaging
The app includes:

TeamsMessagingService.kt
This service listens for Firebase messaging events:

Kotlin
<action android:name="com.google.firebase.MESSAGING_EVENT" />
4. Project dependencies
The app module includes Firebase BOM and Firebase libraries:

firebase-analytics
firebase-auth
firebase-firestore
firebase-messaging
5. Recommended Firestore structure
The repository assumes an app model with these collections:

users — account/profile metadata
teams — team definition and metadata
players — roster entries
organizations — organization settings and rules
seasons — season definitions
schedule — games/practices/events
attendance — player attendance records
lineups — lineup assignments
messages — user messaging
team_posts — team wall posts
6. Security rules
Use Firestore security rules that restrict access by:

authenticated user
organization ownership
team membership
role-based checks
Example rule patterns:

users can read/write their own profile
coaches can access their team and organization data
parents can access relevant player/team data
admins can manage organization settings
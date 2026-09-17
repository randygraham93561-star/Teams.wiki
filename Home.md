Teams App
The Teams app is a Firebase-backed Android app for sports teams, coaches, and parents. It supports organization setup, team management, player rosters, schedule items, lineup planning, attendance tracking, and role-based access for admins, coaches, and parents.

What the app does
Lets coaches manage a team and view performance data
Lets admins configure organizations and team rules
Lets parents join teams and stay connected to player information
Stores data in Firestore and uses Firebase Authentication for sign-in
Uses Android Navigation for the app flow and screen transitions
Primary user roles
System Admin
Coach Admin
Coach
Parent
Main app areas
Authentication: login, sign-up, password changes, onboarding
Admin: organization management, dashboard, add team
Coach: team dashboard, roster, lineup, schedule, team wall
Profile and settings
Shared user navigation and role-based menus
Tech stack
Kotlin
Android app module
Android Navigation Component
View Binding
Firebase Authentication
Firebase Firestore
Firebase Cloud Messaging
Material Components
Project structure
app/src/main/java/com/example/teams/MainActivity.kt
app/src/main/java/com/example/teams/data/
app/src/main/java/com/example/teams/ui/
app/src/main/res/layout/
app/src/main/res/navigation/mobile_navigation.xml
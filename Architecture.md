Architecture
The app follows a layered structure with:

UI layer for Android fragments and activities
Data layer for Firestore operations
Model layer for domain objects and Firestore document mappings
High-level structure
Text
app/
  src/
    main/
      java/com/example/teams/
        MainActivity.kt
        data/
          FirestoreRepository.kt
          Models.kt
        ui/
          admin/
          auth/
          coach/
          profile/
          settings/
          reflow/
          slideshow/
          transform/
        util/
          TeamsMessagingService.kt
      res/
        layout/
        navigation/
        values/
        xml/
Main activity
MainActivity.kt is the host activity and handles:

the app bar
drawer navigation
bottom navigation
role-based menu visibility
toolbar updates using Firestore profile and organization data
Navigation
The app navigation is defined in:

app/src/main/res/navigation/mobile_navigation.xml
This includes destination fragments like:

Login
Coach sign-up
Organization settings
Admin dashboard
Coach team
Team wall
Roster
Settings
Profile
Data layer
FirestoreRepository.kt is the central repository for:

users
teams
organizations
seasons
players
games
lineup data
attendance
schedule items
messaging
posts
It wraps Firestore access and exposes suspend functions for async use from fragments and view models.

Models
Models.kt defines the application’s core domain models, including:

UserProfile
Team
Organization
Season
Player
Game
ScheduleItem
Lineup
Attendance
TeamPost
These are mapped to Firestore document structures and support role-based logic.

UI pattern
The app is fragment-based and uses Android Navigation with role-dependent screen visibility. Most UI screens are under the ui/* packages and are often tied directly to Firestore-backed logic.
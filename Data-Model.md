Data Model
The app uses Firestore collections and strongly typed Kotlin data classes to represent sports operations and app relationships.

Core models
UserProfile
Kotlin
data class UserProfile(
    val uid: String? = null,
    val email: String? = null,
    val name: String? = null,
    val role: Map<String, String>? = emptyMap(),
    var tier: String? = "Base",
    val organizationId: String? = null,
    val adminOrgIds: List<String>? = emptyList(),
    val coachOrgIds: List<String>? = emptyList(),
    val teamId: String? = null,
    val playerIds: List<String>? = emptyList(),
    val phoneNumber: String? = null,
    val bio: String? = null
)
Represents account identity and role context.

Team
Kotlin
data class Team(
    val id: String? = null,
    val name: String? = null,
    val customName: String? = null,
    val refereeAdminId: String? = null,
    val coachEmail: String? = null,
    val coachUid: String? = null,
    val playCriteria: PlayCriteria? = PlayCriteria.NONE,
    val totalPoints: Long? = 0L,
    val organizationId: String? = null,
    val seasonId: String? = null,
    val divisionName: String? = null,
    val gender: String? = "Boys",
    val subDivision: String? = null,
    val stats: Map<String, Any>? = emptyMap()
)
Organization
Kotlin
data class Organization(
    val id: String? = null,
    val name: String? = null,
    val contactEmail: String? = null,
    var tier: String? = "Free",
    val isTeamAppSyncEnabled: Boolean? = false,
    val playCriteria: PlayCriteria? = PlayCriteria.NONE,
    val gkFieldRequirement: GKFieldRequirement? = GKFieldRequirement.NONE
)
Season
Kotlin
data class Season(
    val id: String? = null,
    val name: String? = null,
    val organizationId: String? = null,
    val isActive: Boolean? = true,
    var live: Boolean? = false,
    val archivedAt: Date? = null,
    val startDate: Date? = null,
    val endDate: Date? = null,
    val collectPoints: Boolean? = false,
    val maxPointsPerWeekend: Int? = 0,
    val centerRefereePoints: Int? = 0,
    val assistantRefereePoints: Int? = 0,
    val divisions: List<Division>? = emptyList()
)
Player
Kotlin
data class Player(
    val id: String? = null,
    val firstName: String? = null,
    val lastName: String? = null,
    val teamId: String? = null,
    val organizationId: String? = null,
    val age: Int? = null,
    val jerseyNumber: String? = null,
    val position: String? = null,
    val preferredPositions: List<String>? = emptyList(),
    val parentUids: List<String>? = emptyList()
)
Game
Kotlin
data class Game(
    val id: String? = null,
    val gameNumber: Int? = 0,
    val time: String? = "",
    val homeTeamName: String? = null,
    val awayTeamName: String? = null,
    val date: Date? = Date(),
    val status: String? = null,
    val homeScore: Int? = null,
    val awayScore: Int? = null,
    val organizationId: String? = null,
    val seasonId: String? = null
)
ScheduleItem
Kotlin
data class ScheduleItem(
    val id: String? = null,
    val teamId: String? = null,
    val type: ScheduleItemType? = ScheduleItemType.EVENT,
    val title: String? = null,
    val date: Date? = Date(),
    val startTime: String? = null,
    val endTime: String? = null,
    val location: String? = null,
    val description: String? = null,
    val isRecurring: Boolean? = false,
    val recurringDays: List<Int>? = emptyList(),
    val linkedLineupId: String? = null
)
Lineup
Kotlin
data class Lineup(
    val id: String? = null,
    val teamId: String? = null,
    val gameId: String? = null,
    val divisionType: Int? = 11,
    val periodAssignments: List<PeriodAssignment>? = emptyList(),
    val timestamp: Date? = Date()
)
Attendance
Kotlin
data class Attendance(
    val playerId: String? = null,
    val scheduleItemId: String? = null,
    val status: AttendanceStatus? = AttendanceStatus.UNKNOWN,
    val timestamp: Date? = Date()
)
Firestore collection usage
The repository uses collections such as:

users
teams
players
organizations
seasons
games
schedule
lineups
attendance
messages
team_posts

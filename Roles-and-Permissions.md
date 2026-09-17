Roles and Permissions
The app uses a role-based access model to decide what a user can see and do.

Role types
System Admin
Full administrative access
Can manage organizations
Can view high-level system configuration
Has access to system-level management screens
Coach Admin
Can manage coach/admin functions for an organization
Can manage teams within an organization
Can access dashboard and team management features
Coach
Participates as an active team coach
Can manage team details, schedule, roster, and lineup
Can usually access team-specific dashboards
Parent
Connected to players
Can join teams
Can view relevant player information and team context
Restricted to communication and player-related actions
Role logic
The role model is represented in UserProfile:

role: Map<String, String>?
helper methods like:
isSystemAdmin()
isCoachAdmin()
isCoach()
isParent()
These checks are used by MainActivity to determine:

drawer visibility
bottom menu visibility
which fragments are accessible
what data gets displayed in the header and toolbar
Organization and team context
User profiles can include:

organizationId
teamId
adminOrgIds
coachOrgIds
playerIds
This allows the app to scope access based on the current team and organization.


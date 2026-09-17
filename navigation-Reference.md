Navigation Reference
This app uses Android Navigation with mobile_navigation.xml as the main route map.

Main destinations
nav_login

com.example.teams.ui.auth.LoginFragment
layout: fragment_login
nav_coach_auth

com.example.teams.ui.auth.CoachAuthFragment
layout: fragment_coach_auth
nav_change_password

com.example.teams.ui.auth.ChangePasswordFragment
nav_parent_join_team

com.example.teams.ui.coach.ParentJoinTeamFragment
deep link: teams://join/{teamId}
nav_organization_settings

com.example.teams.ui.admin.OrganizationSettingsFragment
nav_manage_organizations

com.example.teams.ui.admin.ManageOrganizationsFragment
nav_edit_organization

com.example.teams.ui.admin.EditOrganizationFragment
nav_organization_selection

com.example.teams.ui.admin.OrganizationSelectionFragment
nav_admin_dashboard

com.example.teams.ui.admin.AdminDashboardFragment
nav_coach_team

com.example.teams.ui.coach.CoachTeamFragment
nav_add_team

com.example.teams.ui.admin.AddTeamFragment
nav_add_schedule_item

com.example.teams.ui.coach.AddScheduleItemFragment
nav_lineup

com.example.teams.ui.coach.LineupFragment
nav_team_wall

com.example.teams.ui.coach.TeamWallFragment
nav_roster

com.example.teams.ui.coach.RosterFragment
nav_player_details

com.example.teams.ui.coach.PlayerDetailsFragment
nav_settings

com.example.teams.ui.settings.SettingsFragment
nav_profile

com.example.teams.ui.profile.ProfileFragment
nav_welcome_setup

com.example.teams.ui.auth.WelcomeSetupFragment
App-level behavior
nav_login and nav_coach_auth hide the drawer and bottom navigation
Different screens show or hide navigation items based on the current user role
The MainActivity updates toolbar title and menu state from the user’s Firestore profile
If you want, I can also produce:

a shorter “starter wiki” version
a more polished product-style documentation set
a page specifically for “Developer Onboarding”
a complete set of Markdown files ready for a docs/ folder in the repo instead of the wiki
[Create new page · randygraham93561-star/Teams Wiki](https://github.com/randygraham93561-star/Teams/wiki/_new)
Ask anything or type @ to add context
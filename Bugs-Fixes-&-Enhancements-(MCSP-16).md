**NOTE:** *This page covers all bug fixes and enhancements enacted by MCSP-16 Team 1*
#

# General
- Enhancement: Updated favicon to current Galvanize Logo
- Fixed root (/) routing error when logged in: used to take you back to login when you're already logged in
- Fixed issue with the back button logging you out and taking you to the Login page
- Fixed admin & student routes to display the correct route URL via the Next.js router
- Fixed update password issue (firebase method wasn't invoked)
- Fixed chat blurb size to auto-size to fit text content
- Refactored all front-end queries to use Axios


# Login Page
- Fixed issue where error screen shows intermittently upon submitting registration
- Fixed issue where submitting registration redirects to the Login page instead of signing in and going to the Student page
- Enhancement: Refactored styling of Login Page and Registration Modal (see old styling on main_old branch)
- Enhancement: Created a loading screen that displays when transitioning from the login page to the Student/Admin page
- Enhancement: Added dynamic alerts for login errors (password too short, passwords don't match, email doesn't exist, incorrect password & attempts left)
- Enhancement: Added dynamic alerts for registration modal when submitting account registration (password too short, passwords don't match, email already exists, registration code is invalid)


# Student Page
- Enhancement: Messages display the date in local time now instead of Greenwich Mean Time
- Enhancement: Added progress bar to the top of student checklist
- Enhancement: Added "Success!" alert when submitting updates successfully to the student checklist
- Enhancement: Updated button layout & styling for student checklist
- Enhancement: Added MCSP info to the student dashboard


# Admin Page
- Enhancement: Messages display the date in local time now instead of Greenwich Mean Time
- Enhancement: Updated styling on the admin dashboard to dynamically resize the font and lengthened display of MCSP student account list containers
- Enhancement: Refactored placeholder data on the Edit page to properly reflect input data format
- Enhancement: defaulted "Cohorts" and "Chat" components to OPEN
- Removed sort feature (was not working properly)


# General
- Enhancement: Update flavicon to current Galvanize Logo
- Fixed root (/) routing error when logged in: used to take you back to login when you're already logged in
- Fixed issue with back button logging you out and taking you to login page
- Fixed admin & student routes to display correct route url via Next router
- Fixed update password issue (firebase method wasn't invoked)
- Fixed chat blurb size to autosize to fit text content


# Login Page
- Fixed issue where error screen shows intermittently upon submitting registration
- Fixed issue where submitting registration redirects to Login page instead of signing-in and going to the Student page
- Enhancement: Refactored styling of Login Page and Registration Modal (see old styling on main_old branch)
- Enhancement: Created loading screen that displays when transitioning from login page to Student/Admin page
- Enhancement: Added dynamic alerts for login errors (password too short, passwords dont match, email doesnt exist, incorrect password & attempts left)
- Enhancement: Added dynamic alerts for registration modal when submitting account registration (password too short, passwords, dont match, email already exists, registration code is invalid)


# Student Page
- Enhancement: Messages display date in local time now instead of Greenwich Mean Time
- Enhancement: Added progress bar to top of student checklist
- Enhancement: Added "Success!" alert when submitting updates successfully to student checklist
- Enhancement: Updated button layout & styling for student checklist
- Enhancement: Added MCSP info to student dashboard


# Admin Page
- Enhancement: Messages display date in local time now instead of Greenwich Mean Time
- Enhancement: Updated styling on admin dashboard to dynamically resize the font and lengthened display of MCSP student account list containers
- Enhancement: Refactored placeholder data on Edit page to properly reflect input data format
- Removed sort feature (was not working properly)

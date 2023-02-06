# General
- Update Student & Admin Pages UI to match new styling on the Login Page
- Update all modals to match the styling of the Register Modal on the Login Page
- Refactor backend table data and remove unnecessary fields 
- Ensure Update account/profile modals on Student & Admin pages work correctly and update page info
- In chat (both Admin & Student page): on [ENTER] key press to submit a message to chat, fix the issue where a new line is added 
- Fix update user profile modal's input title CSS issue (font turns white on hover) 

# Login Page
- On clicking "Forgot your password?": Redirects to a modal/page to request a password recovery/reset that employs the firebase method to send a password recovery email  (example: https://auth.galvanize.com/forgot-password ) ...see firebase web app docs

# Student Page
- Update Student Page UI & modals to match new styling on the Login Page & Register Modal
- Continue to enhance the "Edit Profile Information" Modal, remove unnecessary information
- Hide checklist actions that are not applicable to the student, add a way to self-select what is applicable... modal maybe on first-time login?
- Checklist "Success!" alert should only appear if valid update was submitted and successful

# Admin Page
- Update Admin Page UI & modals to match new styling on the Login Page & Register Modal
- On Admin Edit Page: make it so the currently logged-in account cannot delete itself
- On Admin Edit Page: make it so deleting an admin also deletes their email/pass from firebase
- On Admin Home/Student Detail Page (after clicking student): remove logout and chat (unnecessary)
- On Admin Home/Student Detail Page (after clicking student): fix to allow non-case sensitive student first/last name search and to allow search by first or last name only
- Add functioning sort feature on chat home page for each category



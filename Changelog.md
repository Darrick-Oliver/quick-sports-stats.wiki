# Areto Changelog
This changelog is my way of keeping track of the updates I make to this website. Changes made before 8/16/2021 are not recorded.

## 8/16/2021 - Commenting update

- Fixed issue with deleting comments with replies (now it shows up as [deleted] instead of removing the reply)
- Fixed issue with account creation being blocked
- Added option to edit your own comments, edited comments will be tagged with a timestamp showing the last modification date
- Added a 5 minute grace period, so that edits made within 5 minutes of creation won't show up as edited
- Added more admin options (can now delete any comment)
- Simplified the /api/me server-side code
- Changed behavior of registration, user is now logged in immediately after a successful registration
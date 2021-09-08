This is my way of keeping track of the updates I make to this website. Changes made before 8/16/2021 are not recorded.

## 9/7/2021
- Added filterable tables to player stats
- Fixed issue with dead permalinks crashing the server

## 9/6/2021
- Added MLS stats
- Fixed bug where Seattle Sounders badge was labeled "Portland Trailblazers"
- Changed close comment button box
- Changed last edited title area

## 9/5/2021
- Added full comment context
- Added closable boxes for comment sections
- Added 'time ago' instead of date
- Added titles to show full date
- Fixed small graphical issues, more mobile friendly

## 9/4/2021
- Added comment permalinks and permalink buttons
- Added NBA data refresh every minute (MLS complicated)
- Changed how parentIds work (root is 0)
- Changed some titles, added Areto prefix
- Fixed error with 'delete' button pushed too quickly
- Fixed login text off center

## 9/2/2021
- Fixed dragging images issue
- Fixed blocked dropdowns in edit profile

## 9/1/2021
- Made unique route file names
- Fixed edit profile dropdowns not rendering inline with text
- Added new score navigation system

## 8/31/2021
- Added substitution arrows to MLS box scores
- Added NBA season stats (for players)
- Added sortable columns in stats
- Removed legacy edit profile page
- Fixed an issue with standings tables overflowing

## 8/28/2021
- Added live MLS and NBA standings
- Added case insensitive login
- Separated scores and standings
- Fixed 404 page not showing when in an invalid /mls subdirectory
- Fixed issue with relative links in comments
- Fixed regex problem returning other user's comments with a shorter username ('darr' would return comments from 'darrick')

## 8/27/2021
- Added sticky footer with GitHub/LinkedIn info
- Added flairs to comments
- Added parallax effect to home page image links
- Fixed bug with MLS box scores showing 0 if percentage is undefined
- Fixed issue where MLS box score wouldn't display during a game
- Fixed an issue with postponed MLS games
- Fixed map key errors with MLS tables
- Fixed default edit flair settings
- Modified MLS box score ordering (ordered by starters, then position, then minutes)

## 8/21/2021
- Fixed NBA scores hanging, switched API

## 8/18/2021
- Fixed live MLS status on cards
- Added favorite teams to public profile

## 8/17/2021

- Fixed issue with edit profile overlay showing on change of profile
- Fixed edit/reply boxes in incorrect position after a reply
- Fixed an issue that kept replies/edits open on a [deleted] comment
- Fixed bug with profile that has no comments
- Fixed broken 404 page, lack of 404's on illegal profiles (i.e. user/[deleted])
- Added a confirmation before deleting comments
- Added extra measures to ensure case-sensitive uniqueness of usernames/emails
- Added case insensitive profile redirects
- Added error handling for deleted comments
- Changed user context to stringified JSON, parsed in individual components (easier to expand to favorite teams, etc)

## 8/16/2021

- Fixed issue with deleting comments with replies (now it shows up as [deleted] instead of removing the reply)
- Fixed issue with account creation being blocked
- Added option to edit your own comments, edited comments will be tagged with a timestamp showing the last modification date
- Added a 5 minute grace period, so that edits made within 5 minutes of creation won't show up as edited
- Added more admin options (can now delete any comment)
- Simplified the /api/me server-side code
- Changed behavior of registration, user is now logged in immediately after a successful registration
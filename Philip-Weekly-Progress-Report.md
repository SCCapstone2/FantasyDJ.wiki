## May 1, 2017

Made some last-minute changes to code (mostly method comments) before making 1.0 release. Added MIT license file. Met with team for preparation of demo presentation.

## Apr 24, 2017

Fixed and/or deferred bugs found by QA team. Old AngularCLI-based testing system was broken because of updates, so I switched them to Karma CLI. Set up automated Travis CI builds. Met with group to capture video and audio for website.

## Apr 17, 2017

Searched for bugs on GamecockStudy app for the QA milestone.

## Apr 10, 2017

Integrated ng2-cordova-oauth to replace homegrown oauth, but didn't fix mobile login problem. Changed to Authorization Code flow instead of Implicit Grant flow for Spotify auth on mobile, and finally fixed the problem. Added tutorial slides to show on first run. Made some very last-minute tweaks to the theme. Released RC1.

## Apr 03, 2017

Mostly worked (unsuccessfully) on trying to get Spotify to not log out after one hour on mobile. Also, added the ability to import top 200 hits daily via the housekeeper process.

## Mar 27, 2017

Have not been able to accomplish much thanks to outside projects, but did get some good direction from Dr. Vidal regarding a feature enhancement. Also, attempts at improving login persistence have not been successful.

## Mar 20, 2017

Did not work on anything.

## Mar 13, 2017

Before Spring Break: implemented ability to create fake data on the fly to quickly test leagues to completion. Fixed issue with notifications not working. Built and released Beta.

During Spring Break: attempted to make things as easy as possible for client to build the app and test on his own iPhone.

## Feb 27, 2017

Used some basic Ionic styling to make the app look more like an app. Added a SongStat provider so that SongStats can be added directly from the app when songs are added to a league. Fixed a bug in Spotify search where a bad character would make it stop working until the app was restarted.

## Feb 20, 2017

Added sending of push notifications for league invites and turns via Ionic Cloud's web API. Also added starting of league once all songs have been picked. Extended Tom's code and added artwork to search results and opponent playlists.

Added unit tests to housekeeping process using pytest and managed to use them to fix some bugs. Worked toward determining winners and sending push notifications for results.

## Feb 13, 2017

Continued refactor work on housekeeping process and added daily calculation of points.

Also created a web service in Flask to allow authentication with Ionic Cloud so that push notifications could can be received.

## Feb 6, 2017

Worked on tests, continuing on with the suggestions from the scant resources about testing Ionic 2 projects, using Karma and Jasmine. Also helped figure out issue about adding duplicate songs the database when adding songs to leagues.

## Jan 30, 2017

Continued work on housekeeping process, which uses Spotipy and Pyrebase. It now runs as a cron job daily and saves popularity scores from Spotify for all songs being used in league playlists.

Began working on testing, which, for Ionic 2, is not yet well-documented. The only resource for this is a single blog post that shows how to use angular2-cli and karma.

## Jan 23, 2017

Worked on housekeeping process. Decided to use python since it would be running independently of the phone app, and Ionic code, despite using standard web development tools, is not easily refactorable for use simultaneously inside and out of a project.

***

## Dec 4, 2016

Fixed some bugs.

## Nov 27, 2016

Created search page that retrieves tracks from Spotify API and displays basic song info on Ionic cards.

## Nov 20, 2016

Worked on AngularFire2 providers for users and leagues.

## Nov 13, 2016

After much failure while attempting to use the angular2-spotify library, implemented my own angular provider for Spotify and its OAuth.

## Nov 6, 2016

Continued to assist other group members on Milestone 9.

## Oct 30, 2016

Met with most of group to start work on Milestone 9.

## Oct 23, 2016

With discussion with team, created UML for Milestone 8 with UMLet and wrote accompanying writeup.

Discovered that Spotify API does not expose play counts, but only a "popularity" score. Brought up idea of using Last.fm or YouTube as alternative.

## Oct 16, 2016

Helped with formatting requirements document. Continued playing with Ionic 2, TypeScript, Angular 2, and Firebase.

## Oct 9, 2016

Worked on Ionic 2/Firebase tutorial.

## Oct 2, 2016

Reworked personas based on new requirements from client. Researched more wireframing/prototyping tools (JustinMind, Ionic Creator).

## Sept 25, 2016

Worked on Ionic 2 tutorial. Uploaded sketches for M5. Researched wireframing (Pencil, Axure) and color palette (paletton) tools.

## Sept 19, 2016

Added links to milestone pages to their corresponding issues.

Met with team on Friday and worked on sketch for M5.

## Sept 12, 2016

Met with team on Friday.

Discovered upon further investigation of current code that it will definitely have to be updated to the newest version of Ionic to function correctly.

## Sept 6, 2016

Looked over existing project code provided by client (Steve) and Tom. Skimmed over documentation for Ionic framework and managed to build an APK from provided code.

Met with the team for the first time on Friday.

Sent in schedule preference for meetings with Dr. Vidal.
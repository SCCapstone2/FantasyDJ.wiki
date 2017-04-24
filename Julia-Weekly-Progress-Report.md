### Week 28 ( Apr 16 - Apr 22)
Closed bug relating to song preview. Wrote script for video, recorded, and synced video and audio together. Also created website using github pages. 

### Week 27 ( Apr 9 - Apr 15)
Began testing Gamecock Study app. Found multiple bugs.

### Week 26 ( Apr 2 - Apr 8)
More last minute design changes, closed all issues relating to design, made new icons for home page, changed song preview functionality to allow pause and continue play in the search page. 

### Week 25 ( Mar 27 - Apr 1 )
Continued redesigning league page, along with analytics and home page.

### Week 24 ( Mar 20 - Mar 26 ) 
Working on redesigning league page.

### Week 23 ( Mar 13 - 19 )
Redesigned analytics page based on Vidal's feedback.

### Week 22 ( Mar 6 - 12 )
Spring break.

### Week 21 ( Feb 27 - Mar 5 )
Met with Vidal on Tuesday who suggested we add the option to create a testing league that would generate fake data and immediately determine a winner. This solved the problem of leagues with different lengths of days. I worked on updating pages based on whether the league is over and displaying the winner. I also changed the icons on the home page and added a chart to the analytics page to display score changes by day.

### Week 20 ( Feb 20 - 26 )
Met up with Philip to work on merging observable arrays. Ended up coming up with a totally different solution to displaying scores by calling functions from within the template instead. Was able to get all scores displaying and add icons on the league page to show whether user is currently winning or losing. Moved on to working on analytics, used ng2-charts to add a line graph of each song's popularity growth over the week. Currently having issue of the labels not updating to reflect the data, but everything else working well. Problematic for one day leagues used for testing as they do not show any change in popularity. 

### Week 19 ( Feb 13 - Feb 19 )
Meeting with Vidal went well. We were able to show him the draft process and basic push notification. I spent week working on pulling daily scores for songs from the database and converting them to scores for each song in a playlist and then for each user in a league. Currently have it so that correct scores are being displayed on the page, but not in the right place. Need to figure out how to merge the two observable arrays. Slow progress as I have the flu. Also, Sydney quit the project this week.

### Week 18 ( Feb 6 - 12 )
Philip came up with solution to problem I was having with adding songs. Was able to alter the parts of the draft process I had already completed to work with his solution, and I built the rest on top of it. Users now take turns to pick songs, are limited to three songs per league, and cannot choose a song already in the league. 

### Week 17 ( Jan 31 - Feb 5 ) 
Met with Vidal on Tuesday morning. Switched from working on data visualization to draft process as I determined it was of higher priority. Spent a lot of time working on one strategy that should work but does not because of the asynchronous nature of firebase. Firebase and angular make things that should be simple very difficult. Started a different strategy. Found a bug with adding songs, that I also need to fix. 

### Week 16 ( Jan 23 - Jan 30 )
Met with group on Tuesday afternoon. I cleaned out the database from all previous testing in order to test the add song functionality. Adding a song that was already in the database was now working, but adding a new song had a bug. Found and fixed the bug and finally merged that branch to master. Began creating sample data visualization for the analytics after a league ends. 

### Week 15 ( Jan 15 - 22 )
Met with Vidal for first time of the semester on Tuesday. Met briefly with group afterwards. I added issues for the remaining functions and linked them to the beta release milestone. Philip is going to work on the housekeeping function, and I am working on an issue remaining from last semester to fix how songs are added to the db. Right now they are being duplicated. Tom and Sydney said they would work on determining the scores.


-------------------------------------- Winter Break -------------------------------------------------------


### Week 14 (Nov 28 - Dec 1)
Met with Vidal on Monday who said we had all the functionality we needed. Met as a group to create slides and practice presentation.

### Week 13 (Nov 20 - 27)
Created playlist functionality, including new song provider and adding to league provider, built off of search function. From player details page, can click to add new song to a playlist. Currently adds song to user in league and adds song to song table. Also, changed player's league page to display songs for that user in that league. Next step: change how song is added to make sure there is only one instance of a song in the db, and update it's child leagues when there are multiple

### Week 12 (Nov 13 - 19)
Worked on getting only a user's leagues to show up on home screen. Had to spend a lot of time working on figuring out AngularFire2. Ended up being able to use providers that Philip wrote. Finished create league page functionality. Going to work on create playlist next.

### Week 11 (Nov 6 - 12)
Met with Professor Vidal on Monday. Began developing in earnest. I created firebase database and connected it to the app using AngularFire2. Wrote code to list all of a user's leagues on their home page. Clicking on a league name takes you to a detailed page with more info. Working on the create a league page. Still learning Github workflow which is slowing me down. Had to handle a bunch of conflicts from merging. 

### Week 10 (Oct 30 - Nov 5)
Met with Tom and Phillip to get our code repository fixed and we all cloned the master and pulled and pushed changes. We can also all build the project. 

### Week 9 (Oct 23 - 29)
Met with Vidal on Monday. We need to add more details to our requirements but he liked our architecture design. Met with client, Steve, who explained how we should use popularity score.

### Week 8 (Oct 16 - 22)
Worked on architecture design for Milestone 8. Discussed with Philip how the code to calculate winner and update a league's status would flow. He came across issue while checking out Spotify's API, it only provides popularity score for a song, not the number of plays. I asked our client, Steve, about this and he said we should just use popularity score, however still have to figure out exactly how that will work. Worked some more on requirements document before Monday meeting with Vidal.

### Week 7 (Oct 9 - 15)
Met with Dr. Vidal on Monday and discussed more about the project. We walked him through the detailed design and while he gave positive feedback, he also said we might need to increase our functionality. Fall break.


### Week 6 (Oct 2 - 8)
Met with Tom and Philip on Monday to start working on requirement milestone. Discussed using Ionic creator, decided we would each chip in to cover the cost in order to use it to set up the basics of the app collaboratively. Explored using firebase. Hurricane Matthew disrupted most of work the rest of week.


### Week 5 (Sept 25 - Oct 1)

Met with Steve and Professor Vidal on Monday. Received much more detailed description of app functionality from Steve and some suggestions from Professor Vidal. I redid a more thorough rough design to incorporate these new changes, and also to provide an outline with comments for Sydney to create the detailed design. Continued to play around with Ionic.

### Week 4 (Sept 18 - 24)

Did not meet as group this week. Finished Ionic tutorial and created simple app. Scheduled meeting with our client, Steve.

### Week 3 (Sept 11 - 17)

Began Ionic 2 tutorial. 
Met with team on Friday to do rough design. Finished my design over the weekend.


### Week 2 (Sept 3 - Sept 10)

Added all milestones to Github and began looking at ionic.
Met with team on Friday. 



### Week 1 (Aug 29 - Sept 2)

We met briefly as a team on Friday, along with our client, Steve. 

Tom gave us a glimpse of the pre-existing code for the project, and we discussed choosing a theme if we decide to stick with the ionic framework. 

Spent time looking over previous work on the project, including powerpoint presentations and reports. 
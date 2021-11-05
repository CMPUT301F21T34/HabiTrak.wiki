

## Wednesday, November 3rd, 2021

We discussed what final things needed to be completed for project part 3 and relegated/came up with some tasks to begin working on in project part 4

<code>ddvu</code>/<code>fattah</code>: The DatabaseManager class is almost finished. Created and finished implementing the HabitDatabase class which makes the habits compatible with the firestore database. We also implemented the methods to push and retrieve HabitList to/from the database. Also implemented methods to update the name and password of a user.  Still need to implement pushing images and geolocation to the database and retrieving them from the database. Going to work on updating CRC cards and UML diagram. 


<code>pwadhwa</code>/<code>kaaden</code>: Social tab (SocialActivity) has sub-tabs Followers, Following, Requests, and Search (Fragments) where user profiles can be displayed; we are ready to begin work implementing the logic behind following/unfollowing/accepting requests, etc as well as search functions. For the project deadline, we will update the wiki UI design and storyboard. pwadhwa also finished the sign up page and linked it to the database

<code>rajabi</code>/<code>dkryzano</code>: profile UI completed, and much of the work we had to do had to be completed first for the other teams. dkryzano continued to work on backend suggestions. He also handled Merge of feature-profile into feature-social, Finished general implementation of recycler-view branch including creating a class HabitRecycler for handling, merged recycler-view into feature-social. Rajabi touched up on the UI with suggestions from others.Rajabi also looked through the Javadoc comments to make sure all functions and classes had one and wrote the intent testing for this part. dkryzano wrote the parcelable testing.

## Wednesday, October 27th, 2021

We discussed what had been done till now and also discussed how we are going to incorporate the new requirements in our app. Each sub-group discussed how they are going to go forward with their work.

<code>ddvu</code>/<code>fattah</code>: Created the DatabaseManager class. Implemented methods to validate the user and create, delete a user. Also implemented the functionalities to get the attributes related to a user (eg: username, bio). Also implemented methods to update follower, block, and follow request list in the database after adding/removing follower, blocking a user, and sending a follow request to another user. We also implemented methods to retrieve the follower/following lists, block/blockedByLists, followReq/followRequestedList from the database. Going to work on pushing and retrieving the HabitLists (this includes working on retrieving  and pushing habit events, calendar objects, and habit objects)

<code>pwadhwa</code>/<code>kaaden</code>: They have successfully created the login page and the bottom navigation bar with the habits begin displayed. They have decided to change the list View implementation of the habits list into a recycler View as it suits the new requirements to reorder the habits. They also have started working on the UI for the Social tab. Also added an add habit activity which added a new habit to the database.

<code>rajabi</code>/<code>dkryzano</code>: dkryzano continued to work on the backend, taking feedback from the other teams and implementing it to suit their needs. He also implemented HabitList for holding the Habits which extends ArrayList<Habit> with additional functionality for modifing Habits index attribute/ Added index attribute to Habit. rajabi worked on creating the profile fragment UI to match any screen, as well as functionality for the profile UI buttons. 

## Wednesday, October 20th, 2021

We discussed how we want to distribute our workload in our group and what story points to complete first. We decided to prioritize building the backend first i.e the database and connecting it to firestore and also add some UI elements.  

<code>ddvu</code>/<code>fattah</code>: They worked on building the CRC cards in part 2. So they are now building the database manager class and connecting it to the firestore. They are going to work on setting up the firestore database and connecting it with the app. They are also going to work on retrieving the attributes related to a user such as a username,bio,password. They are going to implement methods to push, retrieve and update the follower/following list , block/blocked by lists , follow req / follow requested lists. They are also going to implement database functionalities to validate,create,and delete a user

<code>pwadhwa</code>/<code>kaaden</code>: They worked on the building the UI mockups in part 2. They have started to implement the Activities and Fragments for the app starting with the login page and the Base Activity withholds the bottom navigation bar. They decided to use the Materials Library for building the UI

<code>rajabi</code>/<code>dkryzano</code>: They worked on the profile fragment and the general back end work that the user and habit classes needed for the database and social features. rajabi was busy with other midterms and classwork this week, so the work here was mostly done by dkryzano, who worked on implementing much of the backend user and habit features that would be used by the database and social. No UI work was done this week.

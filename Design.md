## Backlog
<details>
<summary>Backlog</summary>

A * denotes an objective for the halfway point.

### Attributes of Habits:

1.1)* Habits need a **title** (20 Chars long), **reason** (30 Chars long), and **start date** (Year Day Month)

    [Time: 1; Risk Level: Low]

1.2)* Habits need to have a **days of the week selector** (Mon->Sun)

So you can choose every Monday, Weekends, All days, etc.

    [Time: 5; Risk Level: Med]

1.3)* Habits need a **detailed view** (title, reason, date started, days)

    [Time: 3; Risk Level: Low]

1.4)* Habits need a way to be **edited** (All fields) & a way to be **deleted**

    [Time: 3; Risk Level: Low]

1.5)* **Today view**, what habits to be done today (and order)

    [Time: 5; Risk Level: Med]

1.6)* **Habits view** (list of all habits)

    [Time: 2; Risk Level: Low]

1.7) Each habit needs a **streak counter** 

(perhaps a scoring system +1 for each day followed -1 for each day not)

(perhaps a calendar with green days completed and red days missed over time

    [Time: 2-5; Risk Level: Low-Med]

### Attributes of Habit Events:

2.1)* Ability to **add a comment** for each day of each habit (20 Chars)

    [Time: 3; Risk Level: Low]

2.2) Ability to **add a photo** (or take a photo)

    [Time: 5; Risk Level: Med]

2.3)* Ability to **add geo-location**

    [Time: 8; Risk Level: High]

2.4)* **Habit Event View** (of Habit Event details)

    [Time: 3; Risk Level: Low]

2.5)* Habit Event **edit** (ability to edit all attributes of habit event, **mark or un-mark completed**) & **delete**

    [Time: 3; Risk Level: Med]

### Attributes of User:

3.1)* Unique ID (Perhaps Generate a Unique ID with a hash of Email, and Password)

It is not specified for any form of actual secure login and privacy, just some Unique ID but security _should_ be done

    [Time: 5; Risk Level: High]

### Attributes of Social:

4.1) **Ability to follow** (Another User)

    [Time: 5; Risk Level: Med]

4.2) **Ability to grant or deny another following you** (Blocking or private account option)

    [Time: 5; Risk Level: High]

4.3) **Ability to view habits of another you follow** (and habit events including streak) of one you are following

    [Time: 3; Risk Level: Med]

### Should Do:

5.1)* Security (Secure password storage with the use of hashing and hash checking. Not plain text password comparison)

    [Time: 8; Risk Level: Very High]

5.2) Account Verification (Like verification email or google accounts to prevent spam sign-ups)

    [Time: 5-8; Risk Level: High-Very High]

5.3) Account Deletion

    [Time: 2; Risk Level: Low]

5.4) Account Recovery (lost password if implemented)

    [Time: 5; Risk Level: High]

### Could Do:

6.1) Dark mode

    [Time: 3-5; Risk Level: Low-Med]

</details>

## UML Design
<details>
<summary>UML Diagram</summary>

![UML](https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/umlDiagram.png)

</details>

<details>
<summary>CRC Cards</summary>

![CRC Cards](https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/CRC_Cards.png)

</details>

## UI Design
User interface
<details>
<summary>UI</summary>

### Login Page of the App with the email id and password of the user
<p float="left">
<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Login.png" alt="login" width="360px" height="760px"/>
<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Login_Dark.png" alt="login dark" width="360px" height="760px"/>
</p>

### Sign Up Page
<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Signup.png" alt="login" width="360px" height="760px"/>

### Home Page of the App. 

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Home.png" alt="home" width="360px" height="760px"/>
<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Home_Dark.png" alt="home" width="360px" height="760px"/>

The Home Page shows today's tasks and the complete amount of every habit. Clicking the habit takes the user to edit/view the habit. The bottom nav bar takes the user to different activities. 

### Add Event and Add Habit Activity

<p float="left">
<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Add_Event.png" alt="home" width="360px" height="760px"/>

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Add_Habit.png" alt="home" width="360px" height="760px"/>
</p>

Complete event by clicking the checkbox and this fragment open up. Clicking the button on the action bar opens the add habit fragment.

### View/Edit Activity

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/View_Habit.png" alt="home" width="360px" height="760px"/>

View or Edit the selected habit from the main page. There is also an option to delete the habit.

### All Habits

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/All_Habits.png" alt="home" width="360px" height="760px"/>

View all the habits

### Events

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Events.png" alt="home" width="360px" height="760px"/>

Click on a Habit to open a list of events related to that Habit

### Habit Event List

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/View%20Event_List.png" alt="home" width="360px" height="760px"/>

List all the events related to that habit.

### View/Edit Habit Event

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/View_Event.png" alt="home" width="360px" height="760px"/>


List all the details of the event

### User Profile

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Profile.png" alt="profile" width="360px" height="760px"/>

Edit the user details.

### Social Page

<p float="left">
<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Social_Followers.png" alt="home" width="360px" height="760px"/>
<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Social_Following.png" alt="home" width="360px" height="760px"/>
<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Social_Requests.png" alt="home" width="360px" height="760px"/>
<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Social_Search.png" alt="home" width="360px" height="760px"/>
</p>


Find people to follow and view their activities.

### User Social Page

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Social_Profile.png" alt="home" width="360px" height="760px"/>

See the followed user's habits page.

### User Social Habit

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Social_Habit.png" alt="social_habit" width="360px" height="760px"/>

See a particular habit of the following user

### Forgot Password

<img src="https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/ui/Forgot.png" alt="home" width="360px" height="760px"/>


</details>

## Storyboard
<details>
<summary>Storyboard</summary>

![storyboard](https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/storyboard.png)

</details>

## Database Design

<details>
<summary>Database Design v1</summary>

![Database Design v1](https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/database%20design%20v1.png)

</details>

<details>
<summary>Database Design vfinal</summary>

![Database Design vfinal](https://github.com/CMPUT301F21T34/HabiTrak/blob/documents/assets/database%20design%20v.final.png)

</details>
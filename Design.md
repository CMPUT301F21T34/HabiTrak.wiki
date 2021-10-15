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
</details>

<details>
<summary>CRC Cards</summary>

![CRC Cards](https://github.com/CMPUT301F21T34/HabiTrak/blob/UML_Design/assets/CRC_Cards.png)

</details>

## UI Design
User interface
<details>
<summary>UI</summary
### Login Page of the App with the email id and password of the user

![Login Page](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/Login.png)

### Home Page of the App. 

![Home Page](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/Home.png)

The Home Page shows today's tasks and the complete amount of every habit. The user can click the checkbox to go to the complete event fragment. Clicking the habit takes the user to edit/view the habit. The bottom nav bar takes the user to different activities. 

### Add Event and Add Habit Fragment

![Add Event Fragment](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/Add%20Event%20Fragment.png)
![Add Habit Fragment](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/Add%20Habit.png)

Complete event by clicking the checkbox and this fragment open up. Clicking the floating button icon opens the add habit fragment.

### View/Edit Activity

![View/Edit Activity](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/Edit%20Habit.png)

View or Edit the selected habit from the main page. There is also an option to delete the habit.

### All Habits

![View All Habits Activity](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/All%20Habits.png)

View user's habits

### Habit Event Activity

![Habit Events](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/Habit%20Events.png)

A concatenated view of users' habit events. Does not show all the events but click on the habit shows all the events related to that habit.

### All Habit events

![All Habit Events](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/See%20All%20Habit%20Events.png)

List all the events related to that habit.

### View/Edit Habit Event

![View Habit Event](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/Edit%20Habit%20Event.png)

List all the details of the event

### User Profile

![User Profile](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/User%20Profile.png)

Edit the user details. (Changes would be made with further revision)

### Social Page

![Social](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/Social.png)

Find people to follow and view their activities.

### User Social Page

![User Page](https://github.com/CMPUT301F21T34/HabiTrak/blob/UI_Design/assets/Social%20User%20Page.png)

See the followed user's habits page.
</details>

## Storyboard
<details>
<summary>Storyboard</summary>

![storyboard](https://github.com/CMPUT301F21T34/HabiTrak.wiki.git/UI&StoryboardImgs/storyboard.png)
![](C:\Users\kaade\Desktop\School\UofA\fall2021\cmput 301\assignments\project2\HabiTrak.wiki\UI&StoryboardImgs/storyboard.png)
</details>

## Database Design

<details>
<summary>Database Design v1</summary>

![Database Design v1](https://github.com/CMPUT301F21T34/HabiTrak/blob/database/database/database%20design%20v1.png)

</details>
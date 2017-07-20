## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)

---

### App Design

#### Objective
This app will allow users to set daily, weekly, or monthly goals, and will push them to meet their goals. 

#### Audience
This app is targeted towards any person who is trying to break or begin a habit, and will be used anytime in the day.

#### Experience
As a user, I want to be able to set goals with deadlines so that I can improve my lifestyle.

[Back to top ^](#)

---

### Technical

#### Screens
Main schedule screen will contain a calendar to schedule goals. A Today button will bring the user to the today screen, in which they can see the current goals they need to complete. An additional settings screen will allow the user to customize the colors of their scheduling.

#### External services
I will use CoreData, a calendar API, a color picking API, and Eureka, a row selection API.

#### Views, View Controllers, and other Classes
* Views
  scheduling view - contains calendar that can be clicked on to create goals

  options view - used to customize colors of goals

  daily view - shows goals for the day


* View Controllers
  scheduling view controller - will contain code for creating goals and displaying them

  options view - will contain buttons that change color schemes

  daily view - will display the day's goals and can be easily deleted here

  
* Other Classes
  coredatahelper - will contain add and delete and retrieve functions
  

#### Data models


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_finishing a usable build_
    download calendar and learn to implement its features - 1 day

    Create Calendar and Add Goal storyboards - 1 day

    Add code to create goals with coreData - 1 day

    Display Goals on calendar - 1 day

    Add TableView and display goals - 1 day

#### Week 2

    Fix Weird calendar view goal bug - 2 days

    Add completion code - 2 days

    Add notifications - 1 day

#### Week 3
  
    Color up and clean up - 3 days

    Add profile page and point system - 1 day

    Add unlockable themes - 1 day

#### Week 4
_starting the polish_

    Get app-icon and add bonus aesthetic stuff - 3 days

    Buffer time to add any other ideas I might have

#### Week 5
_submitting to the App Store_

  clean up and make finishing touches - 2 days
  get screenshots, description, etc. - 1 day
  

[Back to top ^](#)
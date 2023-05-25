# Topic Selection
Take a look into our [brainstorming process](https://docs.google.com/document/d/1xjZN58PixwAM7IL1R3mbb9gwXnB0Ttfsj8YewLBUyVM/edit?usp=sharing) 

# Measuring Success

We initially defined our goals through OKRs and KPIs. We logged our progress and action items using [GitHub issues](https://github.com/StanfordCS194/win2023-team19/issues). 

### Our OKRs

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-fe515cf8-7fff-17b2-d0d8-6accb1852132"><div dir="ltr" style="margin-left:0pt;" align="left">



Score Key: 0 - Not Started | 0.3 - To Be Determined | 0.5 - On Track | 0.7 - Delivered | 1.0 - Beyond Expectations

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f85de27e-7fff-ff43-e6f8-4c86b9fa46f1"><div dir="ltr" style="margin-left:0pt;" align="left">

  | Objectives and Key Results (OKRs) | Scores and Notes
-- | -- | --
O | Streamline the process of requesting and waiting for a 5-Sure ride |  0.5
KR1 | Understand the needs of the riders and what is currently making the process exhausting    |  0.7
KR2 | Test designs with users to make sure the flow of requesting a ride is intuitive and easy to follow |  0.5
KR3 | Check with users if digitizing the process makes it more convenient for them  |  0.5
| | 
O | Help 5-Sure optimize their system for receiving requests and delegating rides to drivers |  0.5
KR1 | Understand 5-Sure operations and ride dispatch processes   |  0.7
KR2 | Test designs with 5-Sure operators to make the flow of requesting a ride easier |  0.5
KR3 | Check with 5-Sure operators to see if the process is more efficient |  0.5

</div></b>

### Our KPIs
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-a1413f20-7fff-c3c5-a72c-cef77e95c754"><div dir="ltr" style="margin-left:0pt;" align="left">

Key Performance Indicators (KPIs) | Details 
-- | -- 
Increased volume of (unique) users of 5-SURE by 5 - 10%| More unique people requesting rides with our solution than with just the phone calls 
Increased volume of rides by 5-SURE by 10-15%| More rides are requested now that users have the option to request rides via our app (we reduce the barrier to entry)
Reduction of average wait times by 5-10%| We can measure what the average waiting time is on certain days of the week (eg. right now if you call at 11pm on Friday, the wait time is around 50 mins). Once we transition to our app, we want this time to be reduced as digitizing the process is also optimizing it.
5-SURE drivers feel safer| As a rider, you know that you need to be getting into a vehicle with a 5-SURE sticker, but drivers do not feel entirely safe because they have no real way of figuring if the person getting into the vehicle is the correct rider. Our password system is geared towards making drivers feel safer.
Majority of rides are requested via the app| We want the majority of the rides to be requested via our app as opposed to by calling (the current way)



</div><br /></b>

# Rapid Prototyping
Take a look at our [Rapid Prototyping Process](https://docs.google.com/presentation/d/1TE-ywvhxDNx_ZGp6y8J-k3tVJaManrxDUz4z7aVUPwI/edit?usp=sharing)

# User Testing
View our [user flow/test plan](https://docs.google.com/document/d/1fh_zypRETP4Tt69TigkhB3-70stxCewrLxhh0IKSf8o/edit?usp=sharing) and our [testing notes](https://docs.google.com/document/d/1o_vJrbJsa5iI8wY7eWOOaROinvGbDOeZaSMiSWx0TWM/edit?usp=sharing)

# Using midpoint feedback 

One major functionality we added was taking care of authentication. For this, we added a user_credentials table in the back-end to store login and account info for users as well as drivers. We also added the required API endpoints and functions for that.

Since most of our functionality was taken care of by the time we had our midpoint user testing, a lot of our feedback was centered around UI improvements and making the mobile app and website more user friendly (so that users can complete tasks without much difficulty).

Some tasks that came up were: 

## Mobile app 
* Clarify what student ID is 

Originally, our mobile app had "Student ID" as a field for the user to fill out when they requested a ride. This confused our testers, because it is unclear whether this refers to the user's SUNet ID (e.g. jstanford) or their student ID number (e.g. 0572839). To solve this, we changed the name of the field to "SUNet ID."

* After requesting a ride, change to confirmation screen (indicate status)

One of the few parts of the user flow for the mobile app that was not fully fleshed out at the midpoint stage was notifying the user that their ride was confirmed following their request. After they hit "Submit," their request was sent to the server but the form closed and returned the user to the ride home screen immediately. We have since implemented the confirmation screen, making it more clear that their ride request went through.

* Display ETA prior to request and after request

This piece of feedback was tied in with the feedback from the point above. Because we did not have a confirmation screen at the time of testing, the user only saw the average ETA for requesting the ride instead of the ETA for their own ride. Following the implementation of the confirmation screen, they are now able to see the ETA for their ride.

* UI improvements (Make buttons bigger, move header down)

Our app was originally not responsive to different screen sizes. When we tested our app with the other team, we used a phone that was smaller than the one our developer used to develop the app. This resulted in buttons being too small for the user to tap on comfortably, text overflowing past buttons and other containers, the header being too high up, and other UI flaws. Following the midpoint feedback, we have solved these issues with responsive design.

* Refactoring the code base

While this was not a task given to us by the testers, the code base was a bit cluttered when we rushed to get the mobile app ready for the midpoint presentation. Following the midpoint, our developer broke down large amounts of code formerly stored in one screen (`RideHome.js`) and turned them into reusable, cleaner components, which can be seen in "The Project" tab of this wiki.

## Website 
* Redesign button label/meaning in “In Progress” and "Drivers" for clarity

We received feedback during our midpoint presentation that the labels "In-Progress" and "Drivers" were confusing, as our user did not intuitively know which page to navigate to in order to complete a ride. Diving deeper into the issue, we noticed that this confusion stemmed from the lack of fields when there were no drivers on-shift on the backend. In order to solve this problem, we implemented default messages in each of the pages to indicate which screens corresponded to drivers and riders -- for instance, the "Drivers" page now displays a message "No Drivers On Shift" when all drivers are off-shift. We also anticipate that dispatchers will be familiar with their drivers, and will thus be able to recognize names on the Drivers screen when the app is active to distinguish between these pages.
* Status updates and confirmation screens for error guarding

Another piece of feedback we received was a lack of error guarding when riders were assigned to drivers. This problem led to confusion when our test users were assigning a rider to a driver; since there was no confirmation popup, there was no way to reassign a rider after clicking an incorrect field. To avoid this error, we added confirmation popups to our important screens, such as assigning riders, as an extra layer of error guarding.
* UI updates (no hover on non-clickable things, button spacing/grouping, only display information that is essential)

Finally, in our midpoint presentation, we learned that parts of our UI were not intuitive, which ultimately led to a suboptimal user experience. While we expect the dispatcher website to only be used by one individual, we still wanted the website to be intuitive in order to avoid unnecessary delays in 5-SURE operations. One important piece of feedback we received was a lack of navigation buttons -- in order to solve this, we created a common component for the headers of our app and enabled a generic back button to dispatchers to better navigate between screens. Additionally, we realigned the spacing and size of our buttons to make them more prominent. Lastly, we updated our information displays to those of our Figma prototype to only show important information rather than all the information in the database to reduce clutter on each screen.


# Design Decisions
Our design was shaped by our workflow; we wanted to have some way to have both the app and dispatcher be able to see/view/update information in real time. 

This was the initial draft of our system workflow:
<img width="762" alt="System-Diagram" src="https://user-images.githubusercontent.com/48027483/226748365-2c9b6485-b6d2-437f-af9a-be67cfb7c409.png">

In terms of the color scheme, we decided to go with the Stanford colors - since this is an app for a service that is Stanford provided and affiliated. We got our colors from [here](https://identity.stanford.edu/design-elements/color/)

# Reflecting on our project experience 
View our [reflection](https://docs.google.com/document/d/1qaq-VrX8PxSvtzH1ETIMSbB4OetQ4NqRXbLBLNjUabw/edit?usp=sharing)
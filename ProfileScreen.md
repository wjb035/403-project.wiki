# Summary
This Composable Kotlin function displays a UI that shows the profile of the user with their name, all their previous drawings, and their followers. It takes in NavController and UserViewModel as an input. UserViewModel allows us to specifically grab all the important information regarding only the currently logged in user. NavController is what allows a user to navigate through various screens. ProfileScreen specifically is navigated to through the NavBar on the bottom of the screen. 
## TopBar
This helper function generates the topmost bar with the username of the user to show whose account this is.

## ProfileSection
This helper function generates the profile picture and number of followers. It also displays a profile description that can be read by other users. 

## PostSection
This helper function displays all the previous drawings of the user. Each picture can be clicked on, which enlarges it and generates a basic like button. DrawingApi is used to grab all the drawings owned by the current user to display. They are linked by the userId, which is unique to every user. 

# OtherProfileScreen
There is also a second profile screen file called OtherProfileScreen, meant to view the accounts of other users. It has mostly the same functionality as ProfileScreen. The only addition is the ability to follow and unfollow the user being currently viewed through 2 separate buttons.
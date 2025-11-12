# Summary
This Composable Kotlin function displays a UI that shows the profile of the user with their name, all their previous drawings, and their followers. This is done through the UserViewModel and the DrawingApi. UserViewModel allows us to specifically grab all the important information regarding only the currently logged in user. DrawingApi is used to grab all the drawings owned by the current user to display. They are linked by the userId, which is unique to every user. 

## TopBar
This helper function generates the topmost bar with the username of the user to show whose account this is.

## ProfileSection
This helper function generates the profile picture and number of followers. It also displays a profile description that can be read by other users. 

## PostSection
This helper function displays all the previous drawings of the user. Each picture can be clicked on, which enlarges it and generates a basic like button. 

# OtherProfileScreen
There is also a second profile screen file called OtherProfileScreen, meant to view the accounts of other users. It has mostly the same functionality as ProfileScreen. The only addition is the ability to follow and unfollow the user being currently viewed.
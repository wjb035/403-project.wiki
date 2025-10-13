# Summary
This Composable Kotlin function displays a UI that shows the profile of the user with their name, all their previous drawings, and their followers. There is no database implementation at the moment.

## TopBar
This helper function generates the topmost bar with the username of the user to show whose account this is. The name is currently hardcoded into the UI.

## ProfileSection
This helper function generates the profile picture and stats of the user. It also displays a profile description that can be read by other users. 

## PostSection
This helper function displays all the previous drawings of the user. Each picture can be clicked on, which enlarges it and generates a basic like button. The like button is not linked to the database at the moment. 
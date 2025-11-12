# SearchScreen
Main Composable function that creates all of the composables which make up the search screen. It takes in navCon as a parameter so that it can be navigated to with the navigation system. 

* OutlinedTextField is a user input field that takes in a string, and then it filters though the list of all users and displays users that have a part of the current input in their username.
* LazyColumn displays all users in the database. As a user types into the OutlinedTextField, it reduces the number of users displayed as it only shows names that have a part of the current input string.
# SettingScreen
Main Composable function that creates the settings page. Takes in a parameter of NavController and UserViewModel. NavController allows it to be navigated to via the navigation system. Contains a Button that allows you to edit the username and profile picture and description of the user's profile, test Buttons that manually triggers a notification for the sake of testing, and a Button that allows you to permanently delete your account from the app. 

## EditBar
When the Edit button is clicked, it creates two text boxes with OutlinedTextField for editing the user's name and bio. There is a button underneath the fields that saves the information to the user in the database. 

## App.kt
In App.kt, which is in the main directory, is where the notification channel is created. This is done by creating a channel variable set to NotificationChannel(). Since there is only one channel declared, the id and name used as parameters to instantiate it are just channel_id and channel_name. Finally, NotificationManager is used to create the channel. 

## showNotification 
This is the main function that creates the notification channel for notifications to work.

* The notification is stored in a variable called notification and it uses NotificationCompat.Builder to declare it. 
* There is then a if statement for displaying certain notifications if its requisite button was clicked. 
* Finally, a NotificationManager is created locally to display the notification.

## Delete Button
The last button is a delete button for deleting the user's account for if they no longer want to keep it or the drawings in them. 
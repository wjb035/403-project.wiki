# SettingScreen
Main Composable function that creates the settings page. Takes in a parameter of navCon so that it can be navigated to via the navigation system. Contains a Button that allows you to edit the username and description of the user's profile, Switches that turns on and off the various types of notifications, a test Button that manually triggers a notification for the sake of testing, and a Button that allows you to permanently delete your account from the app. 

## showNotification 
This is the main function that creates the notification channel for notifications to work.

* channelId and channelName creates a unique ID so that the machine knows which app the notification is for
* channel stores channelId and channelName as a tuple
* notificationManager creates the actual channel using NotificationManager.createNotificationChannel, which takes in channel. 
* builder makes the notification that is set to be triggered by the test Button
# Summary
This composable Kotlin function displays up to one hundred posts, with the ability to click on a post and like it (actual database implementation not yet applied). 

## Important Variables
 - showDialog (Boolean value that activates a pop up window for any given post one that post has been clicked)
 - postID (String value to keep track of important information about the post -- currently not utilized)


## LazyColumn
Displays 100 posts that can be clicked on to fill a pop-up window. The user is able to scroll through all of these posts. Upon user pressing a post, showDialog is marked as true, and postID stores the number of the post- and a pop window is created using the AlertDialog function.

## AlertDialog
Composable Kotlin function that displays a post's associated image, ID number, and like button. The like button is currently not linked to the database.
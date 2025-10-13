# Summary

This composable Kotlin function creates a simulated whiteboard, and all the details needed for the implementation of this project, including: 
## The ability for the user to:
 - draw on a canvas
 - change the colors of the pencil
 - erase lines they have already drawn
 - change the thickness of the lines that the pencil draws
 - save their drawing to their phone storage
 - reset the canvas from scratch

<img width="395" height="858" alt="image" src="https://github.com/user-attachments/assets/c90ffb55-2b95-41e2-a45c-76858028501c" />


## Function-wide Variables:
 - currentColor (stores the color value that the user is currently drawing in, defaults to black)
 - lines (the list of lines that the user has drawn on the canvas)
 - brushsize (a float value that defines what size the pencil is, defaults to 10)
 - isEraser (boolean value that describes whether the pencil is currently in 'erase' mode)
 - canDraw (boolean value that describes if the player can draw: if they can, the canvas will accept any lines made)
 - remainingTime (float value storing how much time the player has left to draw on the canvas)
 - countdown (displays the current time to the player)
 - userHasStarted (boolean value that determines whether the "start" button has been pressed already)
 - prompt (stores the prompt for later use)



## Buttons
 - Home: Uses the passed-in NavController to navigate back to the skeleton home screen of the app
 - Ready: Upon being clicked, starts the drawing timer. This sets both userHasStarted and canDraw to true, so the time starts and the canvas unlocks for the user.
- Reset: Completely clears the lines off the user's screen, meaning they can restart their drawing. 
- Save: Saves the drawing to the user's device
- Erase: Marks isEraser as true, allowing the player to erase their lines.


## Canvas
The canvas is a 400 by 400 space of screen that consumes the drag gesture of the user, and converts it into a line which is stored in the list of lines. Various pieces of information critical to the existence of a line are stored, such as the start, end, color, and brush size. 

### Important Variables
 - endOBS: Boolean value that determines whether the end of a line is "out of bounds". If it is- then that part of a line is cut off. This allows the canvas to have a designated area that does not extend off screen.
 - startOBS: Boolean value that determines whether the start of a line is "out of bounds". While intuitively this might seem unnecessary (since the canvas is only over a certain area of the screen, and any lines started outside of this wouldn't be added), this variable is **highly** necessary to the establishment of boundaries. Without this variable, the user can draw outside of the boundary if their drag gesture is fast enough.

## Backend overview
The backend of the android app consists of four separate components working in unison:
1. An example **Android app** that contains the user interface for a login page and registration page.
2. A Java-based *API communication layer* using **Retrofit** and JDBC.
3. A **Spring Boot backend server** that handles the logic and SQL queries for the database.
4. A **MySQL Database** that stores user credentials (username, password, etc.)


# Functions
## selectColor
Maps the color button the user selects to their brush color. Once that button is picked, the flag is set for currentColor to change to that value. 

## brushSizeSelector
If the user enters a valid value, the brush size is changed to that value. If the value entered is invalid or empty, we keep the current size. 
### Important Variables
 - isEraser: Works in tandem with keepMode to ensure that the user isn't unintentionally switching back to "draw" mode if they're supposed to be erasing. 
 - keepMode: If the user is currently in "eraser" mode, then this is required to ensure that they are still in "eraser" mode after changing the brush thickness. 


## saveDrawing 

Converts the list of lines into a bitmap using the coordinates, color, and width of the line the user has selected. It saves this bitmap as an image (setting the file name to the current time), and saves it to a specific directory for the whiteboard simulator as a PNG. If it is unable to, it simply displays a non-intrusive notification to the user.

# Backend
## Android app
The android app provides a user interface for registration and login. It is built using Java, Kotlin, and XML. It communicates with the backend via Retrofit.
The app itself currently consists of two screens, a login screen and a register screen:

<img width="375" height="844" alt="Screenshot 2025-10-13 084730" src="https://github.com/user-attachments/assets/438f6900-93bb-47c6-bdda-3a05b5d57b74" />

<img width="379" height="840" alt="Screenshot 2025-10-13 085153" src="https://github.com/user-attachments/assets/60162c5a-e066-4343-b6c9-f3ba96773e36" />

### Android app components:
* **Activities**
   * `LoginActivity.java` handles user login.
   * `RegisterActivity.java` handles user registration
   * `MainActivity.java` displays the main-screen post-login. Currently, it only redirects user to Login
* **Network Layer**
   * `ApiService.java` defines endpoints /login and /register
   * `RetrofitClient.java` configures Retrofit with backend base URL
* **Model**
   * `User.java` Represents user data (username and password)

### UI Workflow:
1. Upon launching the application, the user will be greeted with a login screen. From there, they can enter a username and password to log into the app.
2. If the user is found in the database, then a toast will appear reading "Login successful." Else it will display "Login failed."
3. The user can press "No account? Register" button to navigate from login screen to register screen.
4. The user can also press "Already have an account? Register" to navigate from register screen to login screen.

## Retrofit Java Library
*Retrofit* is a type-safe HTTP client for Java/Kotlin that simplifies network interactions. In this project, Retrofit handles the HTTP networking in Android app. More specifically, Retrofit communicates directly with the Spring Boot Backend.
1. The user hits "Register" or "Login"
1. Retrofit converts java objects to JSON objects via GSON converter.
3. Then, Retrofit sends the JSON objects as the request body to the local backend server via IP address.

## Spring Boot Backend
The Spring Boot backend acts as a bridge between the Android app and the MySQL database. It exposes REST APIs and handles the backend logic. More specifically, it processes HTTPS requests, validates input, and executes SQL operations. The Spring Boot project was created using https://start.spring.io/.
### Spring Boot Backend Components:
* **Main Files**
   * `BackendApplication.java` acts as the entry point for the Spring Boot server
   * `User.java` is a model class that represents user identity
   * `UserRepository.java` acts as the interface to perform database operations.
   * `UserController.java` handles `/api/users/register` requests and `/api/users/login` requests

 
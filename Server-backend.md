
# Server backend
The backend of the android app consists of four separate segments working in unison:
1. An example **Android app** that contains the user interface for a login page and registration page.
2. A Java-based **API communication layer** using Retrofit and JDBC.
3. A Spring Boot **backend server** that handles the logic and SQL queries for the database.
4. A **MySQL Database** that stores user credentials (username, password, etc.)

Here's a helpful flowchart depicting the four components working together...   

<img width="742" height="512" alt="image" src="https://github.com/user-attachments/assets/7423fe7f-9fa3-49a5-af1f-af9e6954002a" />

## Android app
The android app provides a user interface for registration and login. It is built using Java, Kotlin, and XML. It communicates with the backend via Retrofit.

The app itself currently consists of two screens, a login screen and a register screen.

<img width="375" height="844" alt="Screenshot 2025-10-13 084730" src="https://github.com/user-attachments/assets/438f6900-93bb-47c6-bdda-3a05b5d57b74" />

<img width="379" height="840" alt="Screenshot 2025-10-13 085153" src="https://github.com/user-attachments/assets/60162c5a-e066-4343-b6c9-f3ba96773e36" />

### Components
* **Activities**
   * `LoginActivity.java` handles user login.
   * `RegisterActivity.java` handles user registration
   * `MainActivity.java` displays the main-screen post-login. Currently, it only redirects user to Login
* **Network Layer**
   * `ApiService.java` defines endpoints /login and /register
   * `RetrofitClient.java` configures Retrofit with backend base URL
* **Model**
   * `User.java` Represents user data (username and password)

### UI Workflow
1. Upon launching the application, the user will be greeted with a login screen. From there, they can enter a username and password to log into the app.
2. On the login screen, the user can enter their username and password to log in.
   * If the user is found in the database with matching credentials, then a toast will appear reading "Login successful." Else it will display "Login failed."
4. On the registration screen, the user can register an account by providing a username and a password (which must be typed again).
   * The registration screen has input validation checks to ensure that a user with provided username does not already exist and/or passwords match.
5. The user can press "No account? Register" button to navigate from login screen to register screen.
6. The user can also press "Already have an account? Register" to navigate from register screen to login screen.

## API Communication Layer
*Retrofit* is a type-safe HTTP client for Java/Kotlin that simplifies network interactions. In this project, Retrofit handles the HTTP networking in Android app. More specifically, Retrofit communicates directly with the Spring Boot Backend.
1. The user hits "Register" or "Login"
1. Retrofit converts java objects to JSON objects via GSON converter.
3. Then, Retrofit sends the JSON objects as the request body to the local backend server via IP address.

## Spring Boot Server
The Spring Boot project was created using https://start.spring.io/. The Spring Boot Server acts as a bridge between the Android app and the MySQL database. It exposes REST APIs and handles the backend logic. More specifically, it processes HTTPS requests, validates input, and executes SQL operations. While Spring Boot acts as the API, JDBC driver and MySQL-connector driver actually interface directly with the MySQL Database. 
### Components:
* **Main Files**
   * `BackendApplication.java` acts as the entry point for the Spring Boot server
   * `User.java` is a model class that represents user identity
   * `UserRepository.java` acts as the interface to perform database operations.
   * `UserController.java` handles `/api/users/register` requests and `/api/users/login` requests
   * `Drawing.java`is a model class that represents a drawing entity, with an associated user, image url, and like count.
   * `DrawingRepository.java`acts as the interface, defining methods for sorting the drawings.
   * `DrawingController.java` handles requests to return the drawings and sort them by likes or timestamp, to store the drawing to the users profile, and to like and unlike the drawing.
   * `Prompt.java`is a model class that represents a prompt entity, which uses WordFetch to generate a string that is stored daily.
   * `PromptRepository.java`acts as the interface once more, defining a method to return the latest prompt.
   * `PromptController.java` handles requests to get todays prompt, as well as the scheduling of the next prompt generation. This runs every day at midnight.

## MySQL Database
The user database in MySQL stores user account information for authentication and registration. Usernames are not case sensitive.
* SQL table automatically assigns a unique **user ID** number for each user when they register.
* **Username** field must be between 1-50 characters long.
* **Password** field must be between 1-255 characters long.
* **Bio** field can hold any amount of text.
* **Profile Picture** field must be between 1-255 characters long, stores the profile picture URL.
* **Created_at** is the automatically determined timestamp that the user was created at.

Other tables follow a similar format and include:
   * `Prompts` which stores the prompts and gives them dates and timestamps.
   * `Drawings` which stores the drawings the users create as well as their urls, cached like counts, user ID associations, and timestamps.
   * `Drawing Likes` which stores the likes from each user to each drawing, with automatic deletion of likes upon user termination.
   * `User Settings` which stores user preferences such as theme and notifications
   * `Followers` which stores the follower count for each user and automatically deletes upon user termination.

<img width="510" height="82" alt="Screenshot 2025-10-13 102113" src="https://github.com/user-attachments/assets/b7376941-91ca-4c5a-8c38-214d40e69606" />

## AWS Aurora Database
The SQL database is hosted with Amazon Web Services using Aurora RDS. This server is accessible by the backend and is used to maintain persistent storage for prompts, drawings, users, etc. 

## Firebase
The SQL database stores its images for user drawings and profile pictures as URLs, hosted on Google's Firebase platform. When the user saves their drawing, it is uploaded to the Firebase bucket and the URL to the image is stored in the database.

## Render 
The backend is hosted on a free host called Render- which allows the application to be loaded across multiple devices without requiring that the user connect their own individual instances of the backend code.

### Prompt Storage and Scheduling

The backend contains the WordFetch, WordNetProvider, SchedulerConfig, and BackendWordFetcher kotlin files in the package "prompter." This package is responsible for the daily generation and scheduling of prompts, which are then displayed by each user's device. These programs are explained in detail in the prompt section of this wiki. 

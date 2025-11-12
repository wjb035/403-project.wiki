# Navigation Controller:
* The bottom-half of the screen is dedicated to a persistent navigation bar. 
* The navigation bar contains iconButtons with links to the home

## Basic UI Roadmap:
<img width="75%" height="75%" alt="UIroadmap" src="https://github.com/user-attachments/assets/8847fd33-ad3a-45a6-b17e-113741cea81b" />

# Brief Overview of MainActivity.kt
* Navigation controller is defined in MainActivity.kt
* Every screen is defined and linked via MainActivity.kt
* Navigation controller controls the UI flow
* Navigation controller determines when the bottom navbar appears on the screen.
* When a button is pressed, the button calls NavController which retrieves the appropriate route.
* Icons are currently controlled by function getIconForItem(item), which returns the file path of the appropriate icon when provided a route/(item).

# Navbar
* The bottom-half of the screen is dedicated to a persistent navigation bar. 
* The navbar contains iconButtons with links to the home screen, gallery, user search screen, user profile screen, and settings screen.
* The user cannot access whiteboard screen directly from the navbar. Instead, the whiteboard can be accessed via button on the home screen.

# Icons Used:
<img width="40%" height="40%" alt="Icons" src="https://github.com/user-attachments/assets/acee7ff0-6329-4fa1-b6e1-9cc2402fab70" />

# Concept Art
<img width="40%" height="40%" alt="CSC 403 Splash Screen" src="https://github.com/user-attachments/assets/6586c4b5-7d92-45e1-9c39-56c2111aaaed" />
<img width="40%" height="40%" alt="CSC 403 App Home Screen" src="https://github.com/user-attachments/assets/6300228b-9e07-4b32-8564-7459f919119a" />



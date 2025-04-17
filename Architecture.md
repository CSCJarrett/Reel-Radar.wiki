# Purpose:
This document details information about Reel Radar's frontend and backend architecture. It focuses on the app's structure, components, and tools used to provide a simple and easy-to-use app and how they interact with each other.

# Architecture Diagram
The following diagram illustrates the architecture of Reel Radar and the interaction between components.
![Reel Radar Architecture](https://github.com/user-attachments/assets/e2bc5bb7-90bc-4752-99cd-eb1ce9510429)

# Frontend Architecture

## Tools
* Flutterflow
* Figma

## Components
Pages: Flutterflow allows creation of pages for different screens in the app.

Widgets: Flutterflow includes different drag and drop widgets used to build the UI and interactions in the different pages.
* Textfields: Allow users to input information into the app
* Buttons: Allow users to press a button which triggers events in the app
* Listviews: Displays a scrollable list of items


Figma UI Design: The UI for the app is initially created in Figma which allows easy creation of UI. The UI elements and designs can then be imported into Flutterflow for easy implementation in the app.

## Interactions
* Signing up with an email and password communicates to Firebase which creates the user account.
* Logging in prompts user authentication in Firebase.
* Generating recommendations communicates with the Gemeni cloud function to get the recommendation, and then the OMDb API to display the recommendation.
* Updating profile information such as user profile picture is updated in Firebase
* Recommendations saved in the backlog and user ratings are saved in the user's account in Firebase


# Backend Architecture
The main platform used for backend services is Firebase which is comprised of several different components.
* Firebase Authentication: Verifies user identity using email and password.
* Firestore Database: NoSQL database that stores user information such as their profile picture, saved recommendations, and ratings.
* Firebase Analytics: Records information about user signups and logins as well as custom events such as movie recommendations generated.


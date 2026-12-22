# Android Firebase Shopping List

An Android shopping list app with user accounts, backed by Firebase. It was an assignment for my Software for Mobile Devices course (2024).

## Features

- Register, log in, log out and reset a password by email (Firebase Authentication)
- Add items with a name, quantity and price
- A separate list for each user, updated live from Firebase Realtime Database

## Built with

Java, Firebase Authentication, Firebase Realtime Database, FirebaseUI `FirebaseRecyclerAdapter`, min SDK 26, target SDK 34.

## Run it

1. Create a Firebase project with an Android app using the package name `com.example.assignment4`.
2. Turn on Email/Password sign-in and create a Realtime Database.
3. Replace `app/google-services.json` with the file from your own project.
4. Open the project in Android Studio, let Gradle sync, and run it on Android 8.0 or later.

## Known issue

The Delete button does not remove items. Items are saved under `shopping_list/<user id>/<item id>`, but the delete code points to `shopping_list/<item id>`.

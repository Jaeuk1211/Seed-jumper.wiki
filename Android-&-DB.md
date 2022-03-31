# Android
## Development Environment
* Android Studio Bumblebee | 2021.1.1 Patch 2

## Application Version
* minSdkVersion 27
* targetSdkVersion 31

## Firebase
![firebase](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bd/Firebase_Logo.png/1200px-Firebase_Logo.png)
Google Firebase is a Google-backed application development software that enables developers to develop iOS, Android and Web apps. Firebase provides tools for tracking analytics, reporting and fixing app crashes, creating marketing and product experiment. Firebase is categorized as a NoSQL database program, which stores data in JSON-like documents.

We use Firebase to store and manage our users' exercising records efficiently.

### 1. Connect Android Project to Firebase
Refer to the official [Firebase documentation](https://firebase.google.com/docs/android/setup).

> **Step 1. Sign in [Firebase](https://firebase.google.com/) using your Google account**

> **Step 2. Create a Firebase project**

Make a new project in Firebase Console [Firebase Console](https://console.firebase.google.com/u/0/)

> **Step 3. Register App with Firebase**

> **Step 4. Add a Firebase configuration File**

> **Step 5. Add Firebase SDKs to app**

### 2. Authentication - Google Login
When user signing up in the Android application, you can check the user's information in _Firebase -> Your project -> Authentication -> Users._

Using this process, store user's information and get UID.

### 3. Reatime Database
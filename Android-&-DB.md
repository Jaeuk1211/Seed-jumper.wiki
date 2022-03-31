# Android
## Development Environment
* Android Studio Bumblebee | 2021.1.1 Patch 2

## Application Version
* minSdkVersion 27
* targetSdkVersion 31


# Firebase
![firebase](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bd/Firebase_Logo.png/1200px-Firebase_Logo.png)
Google Firebase is a Google-backed application development software that enables developers to develop iOS, Android and Web apps. Firebase provides tools for tracking analytics, reporting and fixing app crashes, creating marketing and product experiment. Firebase is categorized as a NoSQL database program, which stores data in JSON-like documents.

We use Firebase to store and manage our users' exercising records efficiently.


## 1. Connect Android Project to Firebase
Refer to the official [Firebase documentation](https://firebase.google.com/docs/android/setup).

### **Step 1. Sign in [Firebase](https://firebase.google.com/) using your Google account**

### **Step 2. Create a Firebase project**

Make a new project in [Firebase Console](https://console.firebase.google.com/u/0/)

![firebase1](https://user-images.githubusercontent.com/79966717/161057185-a436585a-6ed2-43d3-b822-29ec05dc8c71.JPG)
![firebase2](https://user-images.githubusercontent.com/79966717/161058157-00ec9899-c466-4734-88de-faa519816c57.JPG)

### **Step 3. Register App with Firebase**  

**1. Click the Android icon or Add app to launch the setup**  

![firebase3](https://user-images.githubusercontent.com/79966717/161057237-7cf77834-6693-474f-a17c-7ae62d93ed49.JPG)

**2. Enter Android package name, App nickname and Debug signing certificate SHA-1**  

![firebase4](https://user-images.githubusercontent.com/79966717/161057248-e2248b6d-973e-40a2-94c6-a52d718bb1ca.JPG)

>
    *Tips for adding SHA-1 key*
     (1) Open Android Studio  
     (2) Click the Gradle button in the upper right.  
     (3) app -> Tasks -> android -> signingReport  
     (4) Copy SHA1  

### **Step 4. Add a Firebase configuration File**

   1. Download **google-services.json** file
   2. Move the configuration file to the **app's module directory (app-level)**
   3. Set **build.gradle(Project)**

>
    buildscript {
    
        repositories {
            google()
            jcenter()

        }
        dependencies {
            classpath 'com.android.tools.build:gradle:4.1.2'
            classpath 'com.google.gms:google-services:4.3.10'

            // NOTE: Do not place your application dependencies here; they belong
            // in the individual module build.gradle files
        }
    }

    allprojects {
        repositories {
            google()
            jcenter()
        
        }
    }


### **Step 5. Add Firebase SDKs to app**

>
    plugins {
      id 'com.android.application'
      id 'com.google.gms.google-services'  // Google Service Plugin
    }

    android {
        compileSdkVersion 31
        buildToolsVersion "29.0.2"
    }

## 2. Authentication - Google Login
When user signing up in the Android application, you can check the user's information in _Firebase -> Your project -> Authentication -> Users._

Using this process, store user's information and get UID.

## 3. Reatime Database

>
    └── project
        └── users
            └── UID
                ├── email: user's email address (=id)
                ├── name: user's name (=nickname)
                ├── pwd:
                ├── weight:
                └── record: 
                      ├── average: 
                      ├── daily:
                      └── total:

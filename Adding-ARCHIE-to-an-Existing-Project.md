This page describes how to set up ARCHIE for use in an existing project in Unity.

> _**NOTE**_ - this set-up process has only been verified with Unity 2019.  The process BREAKS with Unity 2020 due to unresolved issues with the IDE (as of August 2020).  Please adjust accordingly.

# Step 1:  Initialize Firebase Environment
First, you must establish your back-end environment with Firebase.  This is a one-time initialization phase.

1. Create a Firebase account and register for 'Blaze' level membership, if you don't already have it
2. Review the documentation to [add Firebase to your project](https://firebase.google.com/docs/unity/setup) 
    * Create a Firebase project
    * Register your app with Firebase
    * Add Firebase config files to Unity project
3. Enable the following functions in the Firebase console:
    * [Authentication](https://firebase.google.com/docs/auth/unity/start)
    * [Storage](https://firebase.google.com/docs/storage/unity/start)
    * [Cloud Functions](https://firebase.google.com/docs/functions/get-started) (... don't have to actually deploy anything yet ... will take care of this in another step)
4. Download the [Firebase SDK for Unity](https://firebase.google.com/download/unity), and save to a convenient location on your computer
5. Use the [installation method of your choice](https://firebase.google.com/docs/unity/setup#manual_installation) and import the following packages to your app:
    * **Firebase App / Core** (if installing through Package Manager)
    * **Storage** (includes 'Authentication' by default)
    * **Functions**
6. Install the [Firebase CLI tools](https://firebase.google.com/docs/cli) on your local machine


# Step 2:  Deploy ARCHIE Components
The next step is importing the ARCHIE plugin to Unity and deploying the cloud functions to your Firebase environment.  **These scripts are all editable**, so each team can modify them if necessary.

1. Download ARCHIE source code from GitHub
2. Deploy cloud functions to Firebase
    * Connect "cloud_functions" directory to your Firebase instance:
        * $ firebase login
        * $ firebase use --add
        * $ firebase --project <alias_or_project_id>
    * Update "cloud_functions/index.js" if necessary to reflect additional processing logic
    * Export the updated function to Firebase
        * $ firebase deploy
3. Import ARCHIE plugin to Unity
    * Open Unity Package Manager
    * Select "Add" (plus sign), then "Add package from disk"
    * Navigate to ARCHIE source directory, then to "unity_package" directory
    * Select "package.json", then click "Open"


# Step 3:  Integrate App with ARCHIE Framework
The final step incorporates your application into the ARCHIE framework to collect system state and usability feedback data during human testing efforts in the wild.

1. Copy the "config_settings.json" file to Assets > Resources and modify as necessary
    * Current supported settings: config_test_period (value, denomination) and config_ids
2. Create an **empty 2D UI canvas object** in your app scene, and add "ARCHIETestController" script to it
    * The canvas object will be used to display the feedback form
    * _**NOTE**_ - as of Aug. 2020, the default test controller only supports Vuforia.  More library-specific test controller samples coming soon (thumbs up)
3. Modify controller script as necessary to fit into your application, as long as it maintains the following:
    * Call base constructor with Firebase bucket name, settings file path, dummy email / password for authentication
    * "FeedbackRequested()" is called somewhere, with an appropriate reference to the empty 2D canvas 
    * "OnConfigSelected()" is implemented, and the results are handled in Unity's standard "Update()" method

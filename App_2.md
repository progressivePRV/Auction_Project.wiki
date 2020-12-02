## LogIn
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/Aution_app_login.jpeg" width="200" height="395"><br>
Here registered Users will provide the email id and password using which App will call FireBaseAuthentication `signInWithEmailAndPassword` function. which will verify the user.
After this app will call `updateDeviceToken` callable FirebaseCloud function to map the user with the login device, to send the user notification to the mapped device.

In addition to all this as this is the launcher activity for the app, here we will create a notification channel which will be used for sending notifications to the notification tray if it arrives while the app is in the foreground.  

## SignUp
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/Aution_app_sign-up.jpeg" width="200" height="395"><br>
While signing up the user will provide:
 - First Name
 - Last Name
 - Enter Amount(opening Balance)
 - Email
 - Choose password
 - Repeat Password
After clicking on the SignUp Button the App will check for empty field validation, minimum starting Balance is greater than 1, and Choose password and Repeat password are the same. 
 - App will create User Authentication in Firebase.
 - Then call a Firebase Callable function using Firebase Authentication to verify the user. It also generates [FMC](https://github.com/progressivePRV/Auction_Project/wiki/App_2/_edit#notification) registration token and sends it to Server with the user's other data like opening balance.
If while doing any of the above calls app encounter any error, the user will not be created.





## Notification
For this project, we are using Firebase Cloud Messaging [(FMC)](https://firebase.google.com/docs/cloud-messaging) to send the push notifications.
To start with FMC Pre-requesite are => [Setup](https://firebase.google.com/docs/cloud-messaging/android/client)
Brief about the setup:
 - create a firebase project
 - add your android app to the firebase project
 - add dependencies in android
 - register/specify FMC a listener in AndroidManifeat.xml

### Types of Notifications
There are two types of notifications in android. More on that [here](https://firebase.google.com/docs/cloud-messaging/android/receive)
Brief about two types of notification:
 - Background Notification: When App is not running(killed or not started) FCM notification is handled by the Android framework it will show up in the notification curtain(notification tray). clicking on it will start the app.
 - Foreground Notification: When App is running on the screen FCM notification is passed to the registered FCM listener in the app, FMC listener handles it.<br>
`Note: FMC listener is not in UI thread so, can't update the UI`



### Implementation 
(how the app handles the notification and provides data to the server)
 - First, you need to generate an FMC registration token using which firebase can identify the device. You need to store this token into the server so that it can be used to send notifications to specific devices/users.
 - This can change in the future so, every time send the newly generated token to the server on OnNewToken Callback( it will be in FMC listener)
 - If there is a Background notification nothing to do, clicking on it will open the app.
 - If there is a ForeGround notification, after receiving it, using code creates/generates a new notification. In that we have Set:
   - setLargeIcon: an icon will be displayed in the pop-up notification
   - setSmallIcon: an icon will be displayed in the status bar
   - setContentTitle : It is Titile of Notification
   - setContentText : It is body of Notification
   - setContentIntent: This intent should be called on clicking on the notification
   - setAutoCancel: make it disappear after clicking on it
   - setStyle: if the content of your notification is large you might need a drop-down button to show the whole message
   - setDefaults: all other settings to be left at default
   - setPriority: It defines priority, if high means deliver right away if low means delivery after a user unlocks the mobile and save battery.
 - For ForeGround Notification to send/generate notification via App, App needs to have Notification channel(with which device running android 8 and above will not work properly).
 - Notification Channel is created in First Activity (in this case it is login activity).

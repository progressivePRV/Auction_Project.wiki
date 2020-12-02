## Notification
For this project, we are using Firebase Cloud Messaging [(FMC)](https://firebase.google.com/docs/cloud-messaging) to send the push notifications.
To start with FMC Pre-requesite are => [Setup](https://firebase.google.com/docs/cloud-messaging/android/client)
Brife about the setup:
 - create firebase project
 - add your android app to firebase project
 - add dependecies in android
 - register/specify FMC a listner in AndroidManifeat.xml

### Types of Notifications
There are two types of notification in android. More on that [here](https://firebase.google.com/docs/cloud-messaging/android/receive)
Brife about two types of notification:
 - Background Notification: When App is not running(killed or not started) FCM notification is handled by Android framework it will show up in notification curtain(notification tray). clicking on it will start the app.
 - Foreground Notification: When App is running on the screen FCM notification is passed to registered FCM listner in the app, FMC listener handles it.<br>
`Note: FMC listner is not in UI thread so, can't update the UI`



### Implementatioin
 - First, you need to generate an FMC registration token using which firebase ca identify the device. You need to store this token into the server so that it can be used to send notifications to specific devices/users.
 - This can change in the future so, every time send the newly generated token to the server on OnNewToken Callback( it will be in FMC listener)
 - If there is a Background notification nothing to do, clicking on it will open the app.
 - If there is a ForeGround notification, after receiving it, using code creates/generates a new notification. In that we have Set:
   - setLargeIcon: an icon will be displayed in the pop up notification
   - setSmallIcon: an icon will be displayed in the status bar
   - setContentTitle : It is Titile of Notification
   - setContentText : It is body of Notification
   - setContentIntent: This intent should be called on clicking on notification
   - setAutoCancel: make it disappear after clicking on it
   - setStyle: if the content of your notification is large you might need a drop down button to show the whole message
   - setDefaults: all other settings to be left at default
   - setPriority: It defines priority, if high means deliver right away if low means delivery after a user unlocks the mobile and save battery.
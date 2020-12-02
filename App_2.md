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
 - First you need to generate FMC regeistration token using which firebae ca identify the device. You need to store this token into the server so that i can be used to send notipication to specfic device/user.
 - This can change in future so, every time send newly generated token to server on OnNewToken Callback( it will be in FMC listner)
 - If there is Background notification nothing to do it will clicking on it will open the app.
 - If there is ForeGround notification, after receving it, using code create/generate new notificaton. In that we have Set:
  - setLargeIcon : icon will be displayed in pop up notification
  - setSmallIcon : icon will be displayed in status bar
  - setContentTitle : It is Titile of Notification
  - setContentText : It is body of Notification
  - setContentIntent : This intent should be called on clicking on notification
  - setAutoCancel : make it diappere after clicking on it
  - setStyle : if the content of you notification is large you might need drop down button to show whole message
  - setDefaults : all other settings to be left at default
  - setPriority : It defines priority, if hihg means deleiver right away, if low means delivery after user unlocks the mobile and save battry.
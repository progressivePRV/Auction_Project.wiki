# **Auction App**

1. ## **LogIn**
### `Design`
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/Aution_app_login.jpeg" width="200" height="395"><br>
### `Implementation`
Here registered Users will provide the email id and password using which App will call FireBaseAuthentication `signInWithEmailAndPassword` function. which will verify the user.
After this app will call `updateDeviceToken` callable FirebaseCloud function to map the user with the login device, to send the user notification to the mapped device.

In addition to all this as this is the launcher activity for the app, here we will create a notification channel which will be used for sending notifications to the notification tray if it arrives while the app is in the foreground.  

2. ## **SignUp**
### `Design`
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/Aution_app_sign-up.jpeg" width="200" height="395"><br>
While signing up the user will provide:
 - First Name
 - Last Name
 - Enter Amount(opening Balance)
 - Email
 - Choose password
 - Repeat Password<br>
### `Implementation`
> After clicking on the SignUp Button the App will check for empty field validation, minimum starting Balance is greater than 1, and Choose password and >Repeat password are the same. 
> - App will create User Authentication in Firebase.
> - Then call a Firebase Callable function using Firebase Authentication to verify the user. It also generates [FMC](https://github.com/progressivePRV/Auction_Project/wiki/App_2/_edit#notification) registration token and sends it to Server with the user's other data >like opening balance.
>If while doing any of the above calls app encounter any error, the user will not be created.

3. ## **All Auctions**

### `Design`
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/all_auctions.jpeg" width="200" height="395"><br>

As shown in the above screenshot, this is the All Auctions screen that is displayed to the user. Each item in the list will have its item name, auction start date, start bid, and the current highest bid.

### Highest Bidder and Owner.

The item which is displayed in the red color in the list are the list of items that the user is highest bidder and the items displayed in the yellow color are the items that the user have posted for auction.

### `Implementation`

> * User can see all the auction items that are present in the server.
> * If the user is the highest Bidder or the owner then that information is displayed to the user.
> * If the user wants to start a new bid, the he/she can click on the item that has not been bid by him or her and can start their bidding.

The screen of entering the amount to bid is displayed as shown below.

<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/enter_bid_amount.jpeg" width="200" height="395"><be>

4. ## **Placed Bids**

### `Design`
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/placed_bids.jpeg" width="200" height="395"><br>

As shown in the above screenshot, this is the currently placed bids by the user screen that is displayed to the user. Each item in the list will have its item name, auction start date, start bid, and the current highest bid.

### Highest Bidder.

The item which is displayed in the red color in the list are the list of items that the user is the highest bidder and the items displayed.

### `Implementation`

> * User can see all the auction items that the user has taken part of.
> * If the user is the highest Bidder then that information is displayed to the user.
> * The user can click on a item in which the user is not highest bidder and bid. Or the user has also the option of giving up on the bid. THe below screenshot displays the alert box asking the user if the user wants to give up on this bid. The alert box will be displayed only when teh user is the highest bidder and if the user is not the highest bidder the enter amount to bid alert box is displayed.

The alert box using the user that the user is the highest bidder and if the user wants to give up on this bid is as shown below.

<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/give_up_bid.jpeg" width="200" height="395"><be>

5. ## **Won Items**

### `Design`
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/won_items.jpeg" width="200" height="395"><br>

As shown in the above screenshot, all the items won by the user in the auction is displayed in the screen. Each item in the list will have its item name, auction completed date, and won bid amount

### `Implementation`

> * User can see all the auction items that the user has won so far.
> * As mentioned above it displays the item name, date, and the amount for winning.

6. ## **Auction Placed**

### `Design`
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/auctions_placed.jpeg" width="200" height="395"><br>

As shown in the above screenshot, this is the user auction list that is displayed. Each item in the list will have its item name, auction start date, start bid, and the current highest bid.

### Created, In Progress, Completed.

The items are displayed in three categories here based on the color code. The orange displays the items which are in created and no one has started bidding on it yet. The purple one is in progress where the are some bidding going on between different users. Finally the blue one is for showing that the auction is completed for this item.

### `Implementation`

> * User can see all the auction items that the user has posted.
> * Created Auction Items, In Progress Auction Items and Completed Auction Items are differentiated and showed to the user based on three different color codes.
> * Here the user has options based on the items that the user is selecting
> * If an item is posted by the user and yet the bidding has not started then the user will have options to cancel the item by clicking on the item.

The below screenshot shows how a user can cancel a item that has placed for bid. Note this option only comes if the item has not yet gone in the process of bidding.

<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/cancel_bid.jpeg" width="200" height="395"><be>

>* The user has an option to either settle a bid or cancel a bid if the bid is in progress. If the user clicks on settle bid then the money will be taken from the highest bidder and the user will sell the item highest bidder. And if the user clicks on cancel bid then the item will be canceled from the auction list.
 
The alert box using the user when the user clicks on the in progress item.

<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/auctions_placed_options.jpeg" width="200" height="395"><be>

7. ## **Add Money**

### `Design`
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/add_money.jpeg" width="200" height="395"><br>

As shown in the above screenshot, the add money screen is for add money to the user account. The user can view their balance here.

### `Implementation`

> * User can see all the balance amount and the hold amount available at the moment.
> * User has to add the amount to be added and click on add button.

8. ## **Post New Item**

### `Design`
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/post_new_item.jpeg" width="200" height="395"><br>

As shown in the above screenshot, the Post New Item screen is for the user to post a new item for bidding. The user has to enter the item name, start bid amount and the minimum final bid amount.

### `Implementation`

> * User has to enter the Item name
> * The Start bid amount for the item need to entered
> * The minimum final bid amount for the item needs to be entered. So that once the bid reaches the minimum final bid then the user will get notification.

9. ## **Notification**
### `Design`
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/notification_popup.jpeg" width="200" height="395">  
<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/notification_tray.jpeg" width="200" height="395"><br>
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



### `Implementation`
>(how the app handles the notification and provides data to the server)
> - First, you need to generate an FMC registration token using which firebase can identify the device. You need to store this token into the server so >that it can be used to send notifications to specific devices/users.
> - This can change in the future so, every time send the newly generated token to the server on OnNewToken Callback( it will be in FMC listener)
> - If there is a Background notification nothing to do, clicking on it will open the app.
>- If there is a ForeGround notification, after receiving it, using code creates/generates a new notification. In that we have Set:
>   - setLargeIcon: an icon will be displayed in the pop-up notification
>   - setSmallIcon: an icon will be displayed in the status bar
>   - setContentTitle : It is Titile of Notification
>   - setContentText : It is body of Notification
>   - setContentIntent: This intent should be called on clicking on the notification
>   - setAutoCancel: make it disappear after clicking on it
>   - setStyle: if the content of your notification is large you might need a drop-down button to show the whole message
>   - setDefaults: all other settings to be left at default
>   - setPriority: It defines priority, if high means deliver right away if low means delivery after a user unlocks the mobile and save battery.
> - For ForeGround Notification to send/generate notification via App, App needs to have Notification channel(with which device running android 8 and >above will not work properly).
> - Notification Channel is created in First Activity (in this case it is login activity).
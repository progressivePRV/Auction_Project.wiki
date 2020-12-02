# **Bidding App**

## **Firebase functions design**

This project is deployed using firebase. We have created firebase callable functions to carry out the tasks our bidding application requires. The callable functions are as follows:

1. createUser
2. updateDeviceToken
3. addBalance
4. postNewItem
5. bidOnItem
6. acceptBidOnItem
7. getAuctionItems
8. getWonItem
9. getCurrentAuctionItems
10. cancelBid
11. cancelItem
12. getUser
13. getCreatedItems
14. getItem
15. deleteDeviceToken

Every function needs a data and a context to be passed to it. The data is the data required to perform operations in the function and the context is where the authentication information will get passed. Before we proceed to see what each function does, we will see how authentication is done using the context for each function.

### `Authentication`

Whenever a function is called from a client, if the client is a valid signed in firebase auth user, the user auth data will be sent implicitly to the function by the client while calling it. This auth data will be sent in the context object of the function. Here each context will have an object called context.auth, and the auth object in turn has user details like the uid (unique user identifier). While a function is called, we first will check if this auth data is present in the context or not. If yes, we will proceed to perform the operations of the functions. If the auth data is missing, an appropriate exception is thrown. 

### `Callable functions`

NOTE: Please note that all database operations in our functions will be preformed inside a transaction to ensure atomic operations. This ensures that either all operations of a transaction execute successfully, but it one operation fails, the whole transaction fails and no updates are made to the database.

**1. createUser**

    data:{
        "firstName":"aditi",
        "lastName":"rojatkar",
        "balance":200,
        "deviceToken":"<token>"
    }
This functions allows a one to create a new user in cloud firestore database. This user is one who is already created in firebase auth service. We will create a firestore users db to store additional user information. The first name and last name need to be string values, the balance ie. the virtual money in the user account should be a number with value greater than or equal to 1 and the token device which we will further require for push notifications should be a string value. If all these rules are followed while passing the data, the user is successfully created, else the an appropriate exception will be thrown.

**2. updateDeviceToken**

    data:{
        "deviceToken":"<new_token>"
    }
The device token is required for push notifications keeps rotating on the client. Hence we have an endpoint to update this token whenever it rotates. Upon providing a valid device token, the device token associated with the uid found in the context.auth will be updated.

**3. addBalance**

    data:{
        "amount":100
    }
This function allows a one to add virtual money to a user's account (user account associated with the uid found in the context.auth). This amount will get added to the existing balance of the user account. 

**4. postNewItem**

    data:{
        "itemName":"test name",
        "startBid":20,
        "minFinalBid":100
    }

As a user, you are allowed to post a new item for auction using this function. In order to create a new auction item, an item name (string), startBid (price at which bidding will start - number) and minFinalBid (minimum Final Bid value after which user will be notified about the bidding status on item - number) is needed. In order to post a new item, the user needs to have at least 1 dollar in their balance. If the balance is lesser than that, user will be given an appropriate exception. Else, the item will be created successfully and 1 dollar will be deducted from the balance of the user. This item will now we available for bidding to other users.

**5. bidOnItem**

    data:{
        "itemId":"<id>",
        "bid":25
    }
This function allows a user to bid on a posted item. The itemId on which to user wants to bid and the value they are willing to bid for it is required for this functions. The user cannot bid on an item whose bod is already settled. In this case, an exception will be throw to the user. While placing the bid, the user cannot place a bid lesser than the starting bid on the item or a bid value lesser than the latest bid value on the item. The user also cannot place a bid if their account balance is lesser than the bid value they have proposed. In all these scenarios, an appropriate exception will be thrown. The user also needs to pay 1 dollar for every bid they make to the system. Upon a successful bid placement, the a hold equaling to the bid amount will be placed on the user account and the user will get a cloud message saying that they are the highest bidder. Also if they have outbid another user for the item, the outbid user will also get a cloud message saying they are loosing the bid. Finally, if a the bid crosses the minFinalBid on the auction item, the auction owner will be sent a cloud message saying that the minimum bid amount in crossed. 

**6. acceptBidOnItem**

    data:{
        "itemId":"<id>"
    }
If bids have been placed an an auction item, the auction owner has the right to settle the bid using this function. The itemId is required for this. This function will settle the bid on the item with itemId by subtracting the highest bid money from the highest bidders's account balance and adding it to the owner's account balance. In order for a bill to settle in needs to be in progress and have one highest bidder present. Upon successful settlement, appropriate cloud messages will be sent to the buyer and the seller. 

**7. getAuctionItems**

    data:{
    
    }
This function will fetch all the auctions available for bidding for the user. These auction items will have status created or in_progress

**8. getWonItem**

    data:{
    
    }
This function will fetch all the auction items the user has bought (won). User will be the one with the uid specified in the context.auth.

**9. getCurrentAuctionItems**

    data:{
    
    } 
This function will fetch all the auction items on which the user has bid. All these items will have status in_progress and the user may or may not be the current highest bidder on the items currently.

**10. cancelBid**

    data:{
        "itemId":"<id>"
    } 
Using this function, a user can revoke a bid on an item whose auction is in_progress. In order to revoke a bid, the user should be the highest bidder on the item. When the user revokes their bid, the current bidder becomes a previous highest bidder of the item who has sufficient account balance to honor their respective bid. Upon successful revoking, the user's account balance will be credited with the bid value they had placed and the new highest bidder's account will be debited (put a hold on) with their previous bid value. The new current bidder will now be sent a cloud message saying that they are the highest bidder on the product. 

**11. cancelItem**

    data:{
        "itemId":"<id>"
    } 
This function allows an auction owner to remove this auction from the application. The owner cannot remove an auction which has already been completed. Upon removing an auction, if it has a current highest bidder, the bid value will be credited in the bidder's account balance and they will be sent a cloud message specifying that the item has been deleted. 

**12. getUser**

    data:{

    } 
This function fetches the user details of the logged in user.

**13. getCreatedItems**

    data:{

    } 
This functions fetches all the auction items created by the logged in user.

**14. getItem**

    data:{
        "itemId":"<id>"
    } 
This function fetches the item details of a specific item.

**2. deleteDeviceToken**

    data:{
        
    }
Using this function, a user can delete a  device token associated with the uid found in the context.auth. This function would be called to remove the device token when user logs out. Upon deleting the device token, the user will no longer get the push notifications for that user until a new one is saved to the user account. 


### `Database Schema`

For our application, we have user cloud firestore for storing all data
We have the following two collection in our database.

**1. users**

This collection stores all the user in the system. It has the following structure. 

<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/users.png" width="1000" height="500"><br>
[Database schema](https://github.com/progressivePRV/Auction_Project/blob/main/Images/user.png)

    {
      "name": "user name",
      "device_token": "token associated with user device",
      "won_items": [ //array list of all items user has won in auctions
        {
          "item_price": <price user paid for the item>,
          "item_name": "name of the item",
          "itemId": "id of the item",
          "buying_date": "date on which the item was bought by user"
        }
      ],
      "balance": <current user account balance>,
      "hold": <current hold on user balance>
    }

**2. Auctions**

This collection stores all the auction items present in the system. It has the following structure

<img src="https://github.com/progressivePRV/Auction_Project/blob/main/Images/auctions.png" width="1000" height="500"><br>
[Database schema](https://github.com/progressivePRV/Auction_Project/blob/main/Images/auctions.png)

    {
      "owner_id": "user id of auction owner/creator",
      "item_name": "name of the item",
      "auction_start_date": "date and time on which auction was created",
      "min_final_bid": <minimum final bid about>,
      "start_bid": <starting bid amount>,
      "bidders": { //map of bidders who have bid on this item
        <user_id>: <user bid value>
      },
      "current_highest_bid": <current highest bid value>,
      "auction_update_date": "date and time when the auction was last updated",
      "current_highest_bid_user": "current highest bidder id",
      "auction_end_date": "date and time when the auction was settled",
      "auction_status": "status of the auction. This can be the following values-> [created, in_progress, complete]"
    }
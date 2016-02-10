# Navigation
1. [Things](https://github.com/Hegberg/Agile_Android_Abstracts/wiki/Use-Case#bidding)
2. [Status](https://github.com/Hegberg/Agile_Android_Abstracts/wiki/Use-Case#status)
3. [User Profile](https://github.com/Hegberg/Agile_Android_Abstracts/wiki/Use-Case#userprofile)
4. [Searching](https://github.com/Hegberg/Agile_Android_Abstracts/wiki/Use-Case#searching)
5. [Bidding](https://github.com/Hegberg/Agile_Android_Abstracts/wiki/Use-Case#bidding)
6. [Borrowed](https://github.com/Hegberg/Agile_Android_Abstracts/wiki/Use-Case#bidding)
7. [Returning](https://github.com/Hegberg/Agile_Android_Abstracts/wiki/Use-Case#bidding)
8. [Offline Behaviour](https://github.com/Hegberg/Agile_Android_Abstracts/wiki/Use-Case#bidding)



### Status
|6                   |                                                      |
|--------------------|:----------------------------| 
|Use Case Name       |View Status|
|Participating Actors|Owner, Borrower|
|Goal                |Owner and Borrower can see status of an item|
|Trigger             |None|
|Precondition        |Item that is being looked at exists|
|Postcondition       |None|
|Basic Flow          |1. The system shows the Owner and/or the Borrower the status of an item|
|Exceptions          |	|
|Include             ||                                                 
|Related Artifacts   |02.01.01|



### UserProfile
|7                   |                                                      |
|--------------------|:----------------------------| 
|Use Case Name       |Create Profile|
|Participating Actors|Owner|
|Goal                |Owner can create a profile with a unique username and a contact information|
|Trigger             |Owner creates a profile|
|Precondition        |Owner does not have a profile|
|Postcondition       |Owner has a profile|
|Basic Flow          |1. The system gives a user the option to create a profile|
|                    |2. The user selects to create a profile|
|                    |3. The user enters a unique username and contact information|
|                    |4. The system creates the new profile|
|Exceptions          |Usernames cannot be duplicated|
|Include             ||                                                
|Related Artifacts   |03.01.01|



|8                   |                                                      |
|--------------------|:----------------------------| 
|Use Case Name       |Edit Profile|
|Participating Actors|Owner|
|Goal                |Owner can edit their contact information|
|Trigger             |Owner selects Edit Profile in My Profile|
|Precondition        |Owner has a profile|
|Postcondition       |Owner has an updated profile|
|Basic Flow          |1. The Owner selects the Edit Profile option in My Profile|
|                    |2. The Owner changes any of their contact information|
|                    |3. The system updates any changed contact information|
|Exceptions          ||
|Include             ||                                                
|Related Artifacts   |03.02.01|



|9                   |                                                      |
|--------------------|:----------------------------| 
|Use Case Name       |Retrieve Profile Information|
|Participating Actors|User|
|Goal                |User can select a Username and retrieve it's Contact Information|
|Trigger             |User selects a Username|
|Precondition        |Username visible to select|
|Postcondition       |None|
|Basic Flow          |1. The User selects the Username that they want the Contact Information for|
|                    |2. The selected Users Contact Information is displayed|
|Exceptions          ||
|Include             ||                                                
|Related Artifacts   |03.03.01|


###Searching
|10                  |                                                      |
|--------------------|:----------------------------| 
|Use Case Name       |Keyword Search|
|Participating Actors|User|
|Goal                |User can search through Non-Borrowed items with keywords|
|Trigger             |User presses button to search|
|Precondition        |User enters a set of Keywords to search with|
|Postcondition       |User gets list of Non-Borrowed items whose description contains all the keywords.|
|Basic Flow          |1. The User enters keywords to search|
|                    |2. The user presses the search button|
|                    |3. The system shows list of Non-Borrowed whose description contains all the keywords.|
|Exceptions          ||
|Include             ||                                                
|Related Artifacts   |04.01.01|



|11                  |                                                      |
|--------------------|:----------------------------| 
|Use Case Name       |No Keyword Search|
|Participating Actors|User|
|Goal                |User can search through all Non-Borrowed items|
|Trigger             |User presses button to search|
|Precondition        |No keywords entered|
|Postcondition       |User gets list of all Non-Borrowed items with their description, owner username, and status.|
|Basic Flow          |1. The User presses the search button while leaving the keyword field blank|
|                    |2. The system shows list of Non-Borrowed items with their description, owner username, and status.|
|Exceptions          ||
|Include             ||                                                
|Related Artifacts   |04.02.01|


### Bidding

|12                  |                                                      |
|--------------------|:----------------------------| 
|Use Case Name       |BidForItem|
|Participating Actors|Borrower|
|Goal                |Borrower bids for an item (dollars per hour)|
|Trigger             |Borrower chooses the amount to bid (dollars per hour)|
|Precondition        |Item that is being bid on exists and is available|
|Postcondition       |A bidding request is sent to the owner, info is saved to past bids in the borrowers profile|
|Basic Flow          |1	. The borrower sets a bid amound (dollars per hour)|
                      2	. A notification is sent to the owner.
                      3	. The owner will either accept or decline|
|Exceptions          |	|                                                 
|Related Artifacts   |05.01.01|


|13	             |               |
|--------------------|---------------|
|Use Case Name	     |PendingBids|
|Participating Actors|Borrower|
|Goal	             |List all bids placed|
|Trigger	     |Listing bids that are pending, have not been declined|
|Precondition	     |Borrower has past bids|
|Postcondition	     |On success, the description of past bids are displayed, owner username, and the bid|
|Basic Flow 	     |1. The system shows the borrower all pending bids|
|Exception	     |1. No previous bids that are pending 
                      1.1. The system will display message (No pending bids) and return|
|Related Artifacts   |05.02.01|

|14	             |               |
|--------------------|---------------|
|Use Case Name	     |GetBidNotification|
|Participating Actors|Owner|
|Goal	             |Notify the owner of a bid placed|
|Trigger	     |Borrower sets a bid on an item owned by the owner|
|Precondition	     |The bid request exists|
|Postcondition	     |Bid notification is sent to the owner|
|Basic Flow	     | 1. The system sends a notification to the owner|
|Exceptions	     |  |
|Related Artifacts   |05.03.01|

|15	             |               |
|--------------------|---------------|
|Use Case Name	     |ListItemsBidded|
|Participating Actors|Owners|
|Goal	             |Display the items that have bids|
|Trigger	     |Owner has clicked the view bids button|
|Precondition	     |The owner has items with bids|
|Postcondition	     |A list of items and the bid amount is displayed|
|Basic Flow	     |1.The owner will click the view items button|
                      2.The list of items with bids will be displayed|
|Exceptions	     |1. The owner has no items|
                      1.1. The system displays an error message and returns to main screen|
|Related Artifacts   |05.04.01|

|16	             |               |
|--------------------|---------------|	
|Use Case Name	     |ViewItemBidded |
|Participating Actors|Owner |
|Goal	             |View specific item for bid|
|Trigger	     |Owner chooses a specific item from a list of items|
|Precondition	     |The item exists|
|Postcondition	     |The items information is displayed|
|Basic Flow	     |1. The system displays the items information|
|Include	     |ListItemsForBid|
|Related Artifacts   |05.05.01|


|17	             |               |
|--------------------|---------------|
|Use Case Name	     |AcceptBid|
|Participating Actors|Owner|
|Goal	             |Accept a bid on items, bid made by the borrower|
|Trigger	     |The owner accepts the bid|
|Precondition	     |The item exists and has a bid placed by a borrower|
|Postcondition	     |The bid is accepted. The status of the item is changed to borrowed. All other bids are declined|
|Basic Flow	     |1.The user views the item and its bids|
                      2.The user is faced with accept or decline bid|
                      3.The owner accepts the trade|
                      4.The system creates the transaction|
|Include             |ViewItemForBid, StatusItem, DeclineBid|
|Related Artifacts   |05.06.01|




|18	             |               |
|--------------------|---------------|
|Use Case Name	     |DeclineBid|
|Participating Actors|Owner|
|Goal	             |Decline a bid on the owners items proposed by the borrower|
|Trigger	     |The owner declines the bid|
|Precondition	     |The item exists and has a bid placed by a borrower|
|Postcondition	     |The bid is declined|
|Basic Flow	     |1.The user views the item and its bids
                      2.The user is faced with accept or decline bid
                      3.The owner declines the trade
                      4.The system sends status of bid to borrower|
|Include	     |ViewItemForBid, StatusBid|
|Related Artifacts   |05.07.01|










|19                  |               |
|--------------------|---------------|
|Use Case Name	     |ViewBorrowedItems|
|Participating Actors|Borrower| 
|Goal	             |View items that borrower has borrowed (Placed a bid on and the owner has accepted)|
|Trigger	     |The borrow chooses to view current items being borrowed|
|Precondition	     |Borrower has items that are borrowed|
|Postcondition	     |Items are displayed|
|Basic Flow	     |1. Items are displayed with its description, owner and username|
|Exceptions	     |1. If the borrower has no items being borrowed|
|1.1.                |The system will display a message and return to main menu|
|Related Artifacts   |06.01.01|

|20	             |               |
|--------------------|---------------|	
|Use Case Name	     |ViewItemsBorrowed
|Participating Actors|Owner
|Goal	             |View items that are being borrowed. (Owner has accepted a bid on an item of theirs)|
|Trigger	     |The owner chooses to view items of theirs being borrowed|
|Precondition	     |The owner has items being borrowed|
|Postcondition	     |The items are displayed|
|Basic Flow	     |1.Items are displayed with its description, owner name and username|
|Exceptions	     |1.If the owner has no items being borrowed|
|--------------------|1.1. The system will display a message and return to main menu|
|Related Artifacts  |06.02.01|
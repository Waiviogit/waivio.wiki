PAYABLE - helps sponsors keep track of their obligations to users and processing parties and make payments on time.

Sorting:
* Amount - by the amount of reward;
* Time - by time.

If user has unpaid review more than 21 days, orange sign (!) will be showed after tab name in left sidebar.

Filters:
* Over 15 days - the sponsor's congestion in front of the recipient is more than 15 days;
* Over 30 days - the sponsor's congestion in front of the recipient is more than 30 days;
* Over 20 WAIV - the sponsor's mortgage in front of the recipient is more than 20 WAIV.




|`TITLE`| the amount to be paid for all completed campaigns of this sponsor. Look like this "Total: {sum} WAIV (${sum})". |
|---|---|
|`PAY_ALL`|"Pay all" button for payment by all users who are in the list. After clicking, "Pay all" modal window is opened.|

||User card|
|---|---|
|`AVATAR`| after clicking the transition to the sponsor page|
|`USERS_NAME`| after clicking the transition to the sponsor page |
|`WAIVIO_NAME`| after clicking the transition to the sponsor page |
|`ARROW`| after clicking, there is a transition to the payment history between the sponsor user and the executor user (open table)|
|`PAY`| the button "Pay {sum} WAIV to open a modal window for a transaction |
|`DAYS`|show the number of days to each line, from the date of the first unpaid review. Up to 21 days is displayed - in black, more - in orange|

After clicking on the arrow. The table opens.


|TABLE| table where history of actions and transfers between sponsor and selected user is displayed, in chronological order|
|---|---|
|`TITLE`| look like this "Payables: {sponsor} → {user}". |
|`PAY`| the button "Pay {sum} HIVE to open a modal window for a transaction |
|`DAYS`|if the user has unpaid reviews for more than 21 days, then the inscription is displayed in orange - (Over {number} d) near pay button |
|`DATE`| the date of the transfer|
|`ACTION`| additional information about the written review:<ul><li>Review by @{user} (requested by @sponsor)</li><li>Review: {primaryObject}, {secondaryObject}</li><li>Beneficiaries: {mainApp} (3%), {sponsor} (97%)</li></ul> <br>All names (users and objects) are clickable, after clicking the corresponding page opens. In the second line of the review is also clickable, after clicking a full screen of the review of the post opens. All clickable links are highlighted in orange.|
|`DETAILS`| links:<ul><li>Reservation - link to reservation</li><li>Report - link to report</li></ul>|
|`AMOUNT HIVE`| the amount of remuneration for a specific review. The amount for the review, if a new one appears, then a new one is added to the old amount|
|`BALANCE HIVE`| running total |

|`PAY_ALL`| modal window|
|--|--|
|`TITLE`|Do you want to pay all payable?|
|`CROSS`|cross button to close the window|
|`LIST_TITLE`|"Payable list:"|
|`LIST`|list of users to whom payment can be made. Having limit 30-40 transaction per one time. User card in list consist of:<ul><li>checkbox - means the possibility of including the user in the general transaction. Active by default - that means user will be included in transaction.</li><li>user avatar</li><li>username</li><li>payment amount with currency WAIV</li></ul>|
|`TOTAL_AMOUNT`|total amount, that sponsor will pay according to the user list with an active checkbox.|
|`USER_BALANCE`|current sponsor balance|
|`EST_VALUE`|the approximate value of the transaction in the user's currency|
|`NOTE`|Click the button below to be redirected to HiveSigner to complete your transaction.|
|`SUBMIT`|redirect to HiveSigner|
|`CANCEL`|close modal window, cancel action.|

![image](https://user-images.githubusercontent.com/67378322/224719513-660e6994-4160-4e4a-9e29-c7319a9495ad.png)

![image](https://user-images.githubusercontent.com/67378322/224719634-92adb3e1-5558-48cf-be1b-7fb4e0023ef7.png)

![image](https://user-images.githubusercontent.com/67378322/224719751-9498b9a3-81ed-4dee-a56f-2524bcf0f9f4.png)

![image](https://user-images.githubusercontent.com/67378322/224724669-a873c220-5da0-4e5d-810c-a0eab0031ad4.png)


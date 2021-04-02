PAYABLES - helps sponsors keep track of their obligations to users and processing parties and make payments on time.

Sorting:
* amount - by the amount of reward
* time - by time


Filters:
* Over 7 days - the sponsor gets stuck in front of the recipient for more than 7 days
* Over 15 days - the sponsor's congestion in front of the recipient is more than 14 days
* Over 30 days - the sponsor's congestion in front of the recipient is more than 21 days
* Over 10 HIVE - the sponsor's mortgage in front of the recipient is more than 10 HIVE

![2021-03-30_14-13](https://user-images.githubusercontent.com/67378322/112980147-2e078780-9162-11eb-8690-a34064460165.png)

After clicking on the arrow

![2021-03-30_14-14](https://user-images.githubusercontent.com/67378322/112980243-4c6d8300-9162-11eb-879a-8f203d315db4.png)

The table opens
![2021-03-30_14-15](https://user-images.githubusercontent.com/67378322/112980340-6e670580-9162-11eb-8015-ad8b7abdd8d1.png)

|`TITLE`| the amount to be paid for all completed campaigns of this sponsor. Look like this "Total: {sum} HIVE (${sum})". |
|---|---|

||User card|
|---|---|
|`AVATAR`| after clicking the transition to the sponsor page|
|`USER'S NAME`| after clicking the transition to the sponsor page |
|`WAIVIO NAME`| after clicking the transition to the sponsor page |
|`ARROW ICON`| after clicking, there is a transition to the payment history between the sponsor user and the executor user (open table)|
|`PAY`| the button "Pay {sum} HIVE to open a modal window for a transaction |


|TABLE| table where history of actions and transfers between sponsor and selected user is displayed, in chronological order|
|---|---|
|`TITLE`| look like this "Payables: {sponsor} → {user}". |
|`PAY`| the button "Pay {sum} HIVE to open a modal window for a transaction |
|`DATE`| the date of the transfer|
|`ACTION`| additional information about the written review:<ul><li>Review by @{user} (requested by @sponsor)</li><li>Review: {primaryObject}, {secondaryObject}</li><li>Beneficiaries: {mainApp} (3%), {sponsor} (97%)</li></ul> <br>All names (users and objects) are clickable, after clicking the corresponding page opens. In the second line of the review is also clickable, after clicking a full screen of the review of the post opens. All clickable links are highlighted in orange.|
|`DETAILS`| links:<ul><li>Reservation - link to reservation</li><li>Report - link to report</li></ul>|
|`AMOUNT HIVE`| the amount of remuneration for a specific review. The amount for the review, if a new one appears, then a new one is added to the old amount|
|`BALANCE HIVE`| running total |


New:
In order for the sponsor to control late payments (after 21 days - in orange): 
1. Show the number of days to each line 
2. filters 7/14/21 days 
3. show orange (!) if there is a delay > 21 days 
4. In the report, paint with words (Over ... days)
![2021-04-02_13-43](https://user-images.githubusercontent.com/67378322/113409202-74a2ef00-93b9-11eb-8f70-45a64ef44923.png)
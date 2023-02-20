PAYABLE - helps sponsors keep track of their obligations to users and processing parties and make payments on time.

Sorting:
* Amount - by the amount of reward;
* Time - by time.

If user has unpaid review more than 21 days, orange sign (!) will be showed after tab name in left sidebar.

Filters:
* Over 7 days - the sponsor gets stuck in front of the recipient for more than 7 days;
* Over 15 days - the sponsor's congestion in front of the recipient is more than 14 days;
* Over 30 days - the sponsor's congestion in front of the recipient is more than 21 days;
* Over 10 HIVE - the sponsor's mortgage in front of the recipient is more than 10 HIVE.

![2021-11-05_15-17](https://user-images.githubusercontent.com/67378322/140516524-9d4a20a9-f45f-40b8-930a-90c5b37e5757.png)

After clicking on the arrow

![2021-11-05_15-19](https://user-images.githubusercontent.com/67378322/140516534-1094fe5a-032a-4ee1-8205-b1a184c37124.png)


The table opens

![2021-11-05_15-18](https://user-images.githubusercontent.com/67378322/140516531-8cf51d91-5fa6-4809-80fd-184a535d6e95.png)

|`TITLE`| the amount to be paid for all completed campaigns of this sponsor. Look like this "Total: {sum} HIVE (${sum})". |
|---|---|

||User card|
|---|---|
|`AVATAR`| after clicking the transition to the sponsor page|
|`USER'S NAME`| after clicking the transition to the sponsor page |
|`WAIVIO NAME`| after clicking the transition to the sponsor page |
|`ARROW ICON`| after clicking, there is a transition to the payment history between the sponsor user and the executor user (open table)|
|`PAY`| the button "Pay {sum} HIVE to open a modal window for a transaction |
|`DAYS`|show the number of days to each line, from the date of the first unpaid review. Up to 21 days is displayed - in black, more - in orange|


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

### Additional information
- [payable / pay] Add button "Pay all" on Payable tab [#4396](https://github.com/Waiviogit/waivio/issues/4396)
- Add checkboxes and price to pay all mobile window [#4958](https://github.com/Waiviogit/waivio/issues/4958)

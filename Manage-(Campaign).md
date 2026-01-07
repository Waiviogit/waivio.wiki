The page "Manage" displays information about campaigns and user balance.

|`Account Balance`|the table displays information about the balance|
|-----|-----|
|`Title`| "Account balance (WAIV)"|
|`Balance`| the total balance of the user in Manage is displayed|
|`Payable`| the payment amount for completed campaigns is displayed|
|`Reserved`| the payment amount for the reserved review is displayed|
|`Remaining`| the balance of the balance is displayed (Balance - Payables - Reserved = Remaining)|
|`Note`| "* All campaigns will be suspended if accounts payable exceed 30 days"|
![image](https://github.com/user-attachments/assets/32ad0948-d84b-4612-8508-b93ad61a4485)


|`Campaign`|table with active and pending campaigns|
|-----|-----|
|`Title`| "Active and pending campaigns"|
|`Active`| checkbox for campaign activation. Inactive campaign with pending status.|
|`Campaign`| campaign name, by clicking on the campaign name, you can go to the campaign edit page. The name is displayed in orange. <br>You can edit the campaign in statuses: <ul><li>pending - editing a campaign</li></ul>|
|`Status`| campaign statuses: <ul><li>Pending</li><li>Active</li><li>ReachedLimit</li><li>OnHold</li><li>Inactive (after deactivating a campaign, after reloading the campaign page with this status, move to the History table)</li></ul>|
|`Type`| reviews or mentions.|
|`Budget target`| campaign costs: <ul><li>Monthly ({userCurrency}) - total campaign budget</li><li>Reward ({userCurrency}) - amount for 1 review</li></ul>|
|`Current month`| results of the current month:<ul><li>Reserved - the number of only reserved reviews at the moment should be displayed</li><li>Completed - the number of completed reviews should be displayed</li>The numbers are clickable, and up-to-date information is displayed on how many are reserved and how many campaigns have been completed. After clicking, the reservation tab opens with the required campaign filtered and the corresponding status</ul>|
|`Remaining`| display the remainder of unreserved and uncompleted reviews. <br>Monthly / Reward = Remaining; - as soon as the company is established. <br>Remaining - (Reserved + Completed) = Remaining - when backing up and completing a recall.|
|`Note`| "** Only pending campaigns can be edited"|

When campaigns are suspended, all active campaigns transition to the suspended status, with their records remaining in the same table. Entries in the history table remain unaffected.

|`Create new campaign button`| button "Create new campaign" go to the page for creating a new campaign|
|------|--------|
![image](https://github.com/user-attachments/assets/817dde3b-fd14-434d-a05e-98ad36e1a622)


|`History`| all user campaigns|
|-----|-----|
|`Title`| History|
|`From`| from (campaign start date)|
|`Till`| until (campaign end date)|
|`Campaign`| campaign name, by clicking on the campaign name, you can go to the campaign edit page. The name is displayed in orange. |
|`Status`| campaign statuses: <ul><li>Expired</li><li>Inactive</li></ul>|
|`Type`| reviews or mentions.|
|`Rewards`| amount of payments (remuneration) for 1 campaign in campaign currency|
|`Currency`| campaign currency|
|`Reviews`| number of completed reviews|
|`Paid`| paid (WAIV) payment for reviews|
![image](https://github.com/user-attachments/assets/16fb3611-07cb-4653-83d5-f04c0f2ad597)


![image](https://github.com/Waiviogit/waivio/assets/67378322/77ee9167-8194-4705-bc0e-05fc0592482f)



![2021-11-05_14-29](https://user-images.githubusercontent.com/67378322/140510330-a92cce46-2789-46a3-9180-8ed4330dffcc.png)

### Additional information
- [rewards /manage] due to non-payment, the company was suspended, and it disappeared from the list of campaigns altogether. After the debts were cleared, she appeared again. Her status in the table simply had to change. [#6399](https://github.com/Waiviogit/waivio/issues/6399)
- Fix reward amount for contest campaign in Manage table [#8001](https://github.com/Waiviogit/waivio/issues/8001)
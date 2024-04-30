The page "Manage" displays information about campaigns and user balance.

|`ACCOUNT_BALANCE`|the table displays information about the balance|
|-----|-----|
|`TITLE`| "Account balance (WAIV)"|
|`BALANCE`| the total balance of the user in Manage is displayed|
|`PAYABLE`| the payment amount for completed campaigns is displayed|
|`RESERVED`| the payment amount for the reserved review is displayed|
|`REMAINING`| the balance of the balance is displayed (Balance - Payables - Reserved = Remaining)|
|`NOTE_UNDER_TABLE`| "* All campaigns will be suspended if accounts payable exceed 30 days"|

|`CAMPAIGN`|table with active and pending campaigns|
|-----|-----|
|`TITLE`| "Active and pending campaigns"|
|`ACTIVE`| checkbox for campaign activation. Inactive campaign with pending status.|
|`CAMPAIGN`| campaign name, by clicking on the campaign name, you can go to the campaign edit page. The name is displayed in orange. <br>You can edit the campaign in statuses: <ul><li>pending - editing a campaign</li></ul>|
|`STATUS`| campaign statuses: <ul><li>Pending</li><li>Active</li><li>ReachedLimit</li><li>OnHold</li><li>Inactive (after deactivating a campaign, after reloading the campaign page with this status, move to the History table)</li></ul>|
|`TYPE`| reviews|
|`BUDGET_TARGET`| campaign costs: <ul><li>Monthly ({userCurrency}) - total campaign budget</li><li>Reward ({userCurrency}) - amount for 1 review</li></ul>|
|`CURRENT_MONTH`| results of the current month:<ul><li>Reserved - the number of only reserved reviews at the moment should be displayed</li><li>Completed - the number of completed reviews should be displayed</li>The numbers are clickable, and up-to-date information is displayed on how many are reserved and how many campaigns have been completed. After clicking, the reservation tab opens with the required campaign filtered and the corresponding status</ul>|
|`REMAINING`| display the remainder of unreserved and uncompleted reviews. <br>Monthly / Reward = Remaining; - as soon as the company is established. <br>Remaining - (Reserved + Completed) = Remaining - when backing up and completing a recall.|
|`NOTE_UNDER_TABLE`| "** Only pending campaigns can be edited"|

When campaigns are suspended, all active campaigns transition to the suspended status, with their records remaining in the same table. Entries in the history table remain unaffected.

|`CREATE_NEW_CAMPAIGN_BUTTON`| button "Create new campaign" go to the page for creating a new campaign|
|------|--------|

|`HISTORY`| all user campaigns|
|-----|-----|
|`TITLE`| History|
|`FROM`| from (campaign start date)|
|`TILL`| until (campaign end date)|
|`CAMPAIGN`| campaign name, by clicking on the campaign name, you can go to the campaign edit page. The name is displayed in orange. |
|`STATUS`| campaign statuses: <ul><li>Expired</li><li>Inactive</li></ul>|
|`TYPE`| reviews|
|`REWARDS`| amount of payments (remuneration) for 1 campaign in campaign currency|
|`CURRENCY`| campaign currency|
|`REVIEWS`| number of completed reviews|
|`PAID`| paid (WAIV) payment for reviews|

![image](https://github.com/Waiviogit/waivio/assets/67378322/77ee9167-8194-4705-bc0e-05fc0592482f)



![2021-11-05_14-29](https://user-images.githubusercontent.com/67378322/140510330-a92cce46-2789-46a3-9180-8ed4330dffcc.png)

### Additional information
- [rewards /manage] due to non-payment, the company was suspended, and it disappeared from the list of campaigns altogether. After the debts were cleared, she appeared again. Her status in the table simply had to change. [#6399](https://github.com/Waiviogit/waivio/issues/6399)

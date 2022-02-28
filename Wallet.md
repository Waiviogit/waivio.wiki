Main action in wallet:
- Transfer
- Power up
- Power down
- Manage delegation
- Claim rewards
- Swap tokens
- Deposit
- Withdraw

![2022-02-28_10-58](https://user-images.githubusercontent.com/67378322/155954042-5418f09c-5642-4414-bfb4-718002bf4dc8.png)

# Transfer 
Functionality to send money. From one user to another.
After clicking on "Transfer" button, "Transfer funds" modal window is opened.

![2022-02-28_11-03](https://user-images.githubusercontent.com/67378322/155954760-5c2198db-82bf-459c-bd1e-4561fe84f9fc.png)

|||
|---|---|
|`TITLE`|Transfer funds|
|`CLOSE`|cross button to close the window|
|`TO`|field to find a user. <br> Placeholder: Find users <br> After chosen a user, button to clear is opened <br>![2022-02-28_13-26](https://user-images.githubusercontent.com/67378322/155975925-03759cac-c1e4-4721-beeb-d48a8081cda0.png)|
|`AMOUNT`|field to enter amount that user wants to send|
|`CURRENCY`|drop-down to choose the currency that user wants to send. Displays the currencies that the user has. Sorting - First the first three WAIV, HIVE, HBD, after them the rest by price, if currency == 0 then this currencies sorting by alphabet. <br> If user click on Transfer button on Waiv wallet tab, waiv - by default. If on Hive or Hive Engine wallet - hive by default. When the user changes the currency, "Your balance" `BALANCE` change too, depending on currency|
|`BALANCE`|user balance for the chosen currency <br>Your balance {amount} {currency} <br>{amount} {currency} - clickable, it is as max price what user can send. After clicking, the amount is delivered in the amount field. Cursor - pointer|
|`VALUE`|estimated transaction value in usd <br>Estimated transaction value: {number} USD|
|`MEMO`|additional textarea to leave a comment for transaction <br> Placeholder: Additional message to include in this payment|
|`NOTE`|Click the button below to be redirected to HiveSigner to complete your transaction.|
|`CONTINUE`|after clicking "Continue" - redirect to HiveSigner|
|`CANCEL`|button to cancel transaction and close the modal window|

** Highlighted in orange after hovering over: `TO`, `AMOUNT`, `CURRENCY`, `MEMO`.
Error messages:
- Amount has to be higher than 0.
- Amount is required.
- Insufficient funds.


# Power up
Functionality to stake Liquid token. User can power up only for himself.
After clicking on "Power up" button, "Power up" modal window is opened.

![2022-02-28_13-36](https://user-images.githubusercontent.com/67378322/155977329-1f5aecba-d107-42eb-adde-f5a227eab9aa.png)

|||
|---|---|
|`TITLE`|Power up|
|`CLOSE`|cross button to close the window|
|`AMOUNT`|field to enter amount that user wants to stake|
|`MAX`|button to set max amount that user can stake|
|`CURRENCY`|drop-down to choose the currency that user wants to stake. Displays the currencies that the user has. Sorting - First the first two WAIV, HIVE, after them the rest by price, if currency == 0 we don't show this currencies <br> If user click on Power up button on Waiv wallet tab, waiv - by default. If on Hive or Hive Engine wallet - hive by default.  When the user changes the currency, "Your balance" `BALANCE` change too, depending on currency |
|`BALANCE`|user balance for the chosen currency <br>Your balance {amount} {currency} <br>{amount} {currency} - clickable, it is as max price what user can send. After clicking, the amount is delivered in the amount field. Cursor - pointer|
|`NOTICE`|Notice:<BR>Please note that Power Up (staking) is instant, while Power Down (unstaking) takes time:<br>- 4 weeks for Waiv Power (WP);<br>- 13 weeks for Hive Power (HP). <br>Staked funds are released each week for the specified period in equal amounts.|
|`NOTE`|Click the button below to be redirected to HiveSigner to complete your transaction.|
|`CONTINUE`|after clicking "Continue" - redirect to HiveSigner|
|`CANCEL`|button to cancel transaction and close the modal window|


# Power down
Functionality to stake Liquid token. User can power up only for himself.
After clicking on "Power down" button, "Power down" modal window is opened.

![2022-02-28_14-06](https://user-images.githubusercontent.com/67378322/155980889-2721c28d-76ac-4c08-809e-0e3fe99562e0.png)

|||
|---|---|
|`TITLE`|Power down|
|`CLOSE`|cross button to close the window|
|`AMOUNT`|field to enter amount that user wants to unstake|
|`MAX`|button to set max amount that user can unstake|
|`CURRENCY`|drop-down to choose the currency that user wants to unstake. Displays the currencies that the user has. Sorting - First the first three WP, HIVE, after them the rest by price, if currency == 0 we don't show this currencies <br> If user click on Power down button on Waiv wallet tab, WP - by default. If on Hive or Hive Engine wallet - HP by default.  When the user changes the currency, "Your balance" `BALANCE` change too, depending on currency |
|`BALANCE`|user balance for the chosen currency <br>Your balance {amount} {currency} <br>{amount} {currency} - clickable, it is as max price what user can send. After clicking, the amount is delivered in the amount field. Cursor - pointer|
|`NOTICE`|Notice:<BR>Please note that Power Up (staking) is instant, while Power Down (unstaking) takes time:<br>- 4 weeks for Waiv Power (WP);<br>- 13 weeks for Hive Power (HP). <br>Staked funds are released each week for the specified period in equal amounts.|
|`NOTE`|Click the button below to be redirected to HiveSigner to complete your transaction.|
|`CONTINUE`|after clicking "Continue" - redirect to HiveSigner|
|`CANCEL`|button to cancel transaction and close the modal window|



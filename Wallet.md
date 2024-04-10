Main action in wallet:
- [Transfer](https://github.com/Waiviogit/waivio/wiki/Wallet#transfer)
- [Power up](https://github.com/Waiviogit/waivio/wiki/Wallet#power-up)
- [Power down](https://github.com/Waiviogit/waivio/wiki/Wallet#power-down)
- [Manage delegation](https://github.com/Waiviogit/waivio/wiki/Wallet#manage-delegations)
- [Claim rewards](https://github.com/Waiviogit/waivio/wiki/Wallet#claim-rewards)
- [Swap](https://github.com/Waiviogit/waivio/wiki/Wallet#swap)
- [Deposit](https://github.com/Waiviogit/waivio/wiki/Wallet#deposit)
- [Withdraw](https://github.com/Waiviogit/waivio/wiki/Wallet#withdraw)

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
Functionality to stake liquid token. User can power up only for himself.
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

Error messages:
- Amount has to be higher than 0.
- Amount is required.
- Insufficient funds.


# Power down
Functionality to unstake token. User can power up only for himself.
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

Error messages:
- Amount has to be higher than 0.
- Amount is required.
- Insufficient funds.

# Manage delegations
Functionality to delegate staked token to another user. 
After clicking on "Manage delegations" button, "Manage delegations" modal window is opened.

![2022-02-28_14-36](https://user-images.githubusercontent.com/67378322/155985159-ce7ef285-e671-493f-826a-8645deb5c8b1.png)


|||
|----|----|
|`TITLE`|Manage delegations|
|`CLOSE`|cross button to close the window|
|TOKEN|Token: {token} <br>show info about specific token|
|POWER|Available voting power for delegations: {price} {token}P <br> Show the amount of stake for a specific token|
|LIST|user list - here users which have a delegation from authorized user. Each user has: avatar, username, delegation amount (color text - orange), edit button|
|EDIT|open Edit delegation modal window|
|DELEGATE|open Delegate modal window|

||Delegate modal window|
|---|---|
|`TITLE`|Delegate|
|`NOTICE`|Please enter the name of the account that you wish to delegate a portion of your voting power to.|
|`ACCOUNT`|"Target account:" field to find a user. Placeholder: Find users|
|`AMOUNT`|"Amount to delegate:" field to enter amount that user wants to delegate|
|`MAX`|button to set max amount that user can delegate|
|`CURRENCY`|drop-down to choose the currency that user wants to delegate. Displays the currencies that the user has. Sorting - First the first two WAIV, HIVE, after them the rest by price, if currency == 0 we don't show this currencies, but if user delegated to another, and now he has 0 balance, we show this delegation, but "Delegate" button is blocked |
|`BALANCE`|user balance for the chosen currency <br>Your balance {amount} {currency} <br>{amount} {currency} - clickable, it is as max price what user can send. After clicking, the amount is delivered in the amount field. Cursor - pointer|
|`VALUE`|Est. amount: {NUMBER} {userCurrency(USD / CAD / ...}|
|`NOTES`|Please note that delegations are instant, but it will take 7 days for the amount to be returned to your account after undelegation. <br>Click the button below to be redirected to HiveSinger to complete your transaction.|
|`DELEGATE`|after clicking "Delegate" - redirect to HiveSigner. Not active if user or amount is empty|
|`CANCEL`|button to cancel transaction and close the modal window|


![2022-02-28_15-53](https://user-images.githubusercontent.com/67378322/155994873-71bbab58-0e21-4803-95b0-07f2ba0581e8.png)


||Edit delegation modal window|
|---|---|
|`TITLE`|Edit delegation|
|`NOTICE`|Please enter the name of the account that you wish to delegate a portion of your voting power to.|
|`ACCOUNT`|user card with avatar and name. User can't choose another account|
|`AMOUNT`|"Amount to delegate:" field to enter amount that user wants to delegate|
|`MAX`|button to set max amount that user can delegate|
|`CURRENCY`|drop-down to choose the currency that user wants to delegate. Displays the currencies that the user has. Sorting - First the first two WAIV, HIVE, after them the rest by price, if currency == 0 we don't show this currencies, but if user delegated to another, and now he has 0 balance, we show this delegation, but "Delegate" button is blocked |
|`BALANCE`|user balance for the chosen currency <br>Your balance {amount} {currency} <br>{amount} {currency} - clickable, it is as max price what user can send. After clicking, the amount is delivered in the amount field. Cursor - pointer|
|`VALUE`|Est. amount: {NUMBER} {userCurrency(USD / CAD / ...)}|
|`NOTES`|Please note that delegations are instant, but it will take 7 days for the amount to be returned to your account after undelegation. <br>Click the button below to be redirected to HiveSinger to complete your transaction.|
|`SUBMIT`|after clicking "Submit" - redirect to HiveSigner. Not active if amount is empty|
|`CANCEL`|button to cancel action and close the modal window|
|`NOTE`|To remove delegation, click undelegate. - info about delegation |
|`UNDELEGATE`|action to undelegate (return delegation to authorized user)|
 
![2022-02-28_16-07](https://user-images.githubusercontent.com/67378322/155996949-dca8f148-cbca-4101-9036-78c5a014c6ad.png)

About undelegation:
- when user undelegated hive we sent 0 vest;
- when user undelegated hive engine tokens we sent all amount what user has delegated; hive engine has the functionality undelegate not all amount, but some part.
About edit:
- when user edit delegation for hive, what he enters in amount field it will be replaced to the previous delegation; how would 2 operations happen undelegation + new delegation; example: 1(original amount) + 2 (set amount when edit) = 2; 
- when user edit delegation for hive engine tokens, what he enters in amount field it will be added to the previous delegation; example: 1 + 2 = 3;


# Claim rewards
Button to add rewards that user earned to his general balance

![2022-03-01_10-02](https://user-images.githubusercontent.com/67378322/156128961-05328b99-8f26-4815-b474-b499485716a4.png)

# Swap 
Functionality to change (swap) one token to another.
After clicking on "Swap" button, "Swap tokens" modal window is opened.

![2022-03-01_10-06](https://user-images.githubusercontent.com/67378322/156129592-9aff17ec-2d99-46de-842c-9a4e7de1cb63.png)

|||
|---|---|
|`TITLE`|Swap tokens|
|`CLOSE`|cross button to close the window|
|`FROM`|field to enter amount that user wants to swap|
|`TO`|field to show how many tokens user will recieve|
|`MAX`|button to set max amount that user can swap|
|`AMOUNT`|field to enter amount that user wants to swap|
|`CURRENCY`|drop-down to choose the currency that user wants to send. Displays the currencies that the user has. WAIV -> SWAP.HIVE by default. If user chose currency in From, fields in To and Your balance are empty|
|`ARROW`|button to change currency place|
|`BALANCE`|user balance for the chosen currency <br>Your balance {amount} {currency} <br>{amount} {currency} - clickable, it is as max price what user can send. After clicking, the amount is delivered in the amount field. Cursor - pointer|
|`VALUE`|estimated transaction value in usd <br>Estimated transaction value: {number} USD|
|`IMPACT`|Estimated price impact: {number}%|
|`SLIDER`|Max price impact: 0.5%, 1%, 5%, 10%, 25%, 49% <br> slider depends on `IMPACT`|
|`IMPACT_NOTE`|Large transactions may have an impact on the exchange rate. If this impact is greater than the set value, the transaction will be cancelled.|
|`NOTE`|Click the button below to be redirected to HiveSigner to complete your transaction.|
|`SUBMIT`|after clicking "Submit" - redirect to HiveSigner|
|`CANCEL`|button to cancel transaction and close the modal window|

# Deposit
In general, it is instructions for how to bring tokens in hive / hive-engine system.
After clicking on "Deposit" button, "Deposit" modal window is opened.

![2022-03-01_10-53](https://user-images.githubusercontent.com/67378322/156137938-1b6dab04-86fd-48c0-9d87-3145699420b5.png)

|||
|---|---|
|`TITLE`|Deposit|
|`INFO`|All crypto deposits are processed by Hive-Engine.com. Once the deposit is made, you will receive an equal amount of the SWAP version of the deposited token, which can be exchanged for other tokens on the Hive-Engine blockchain. <br>There is a 0.75% fee on deposits (minimum fee 0.001 for HIVE). <br> Please note that you will also have to pay standard network fees when sending cryptos.|
|`STEP_1`|Step 1:<br>Select the crypto token to deposit:<br> Step 1 has `TOKEN_DROPDOWN`|
|`TOKEN_DROPDOWN`|Placeholder: "Select the crypto token"|
|`STEP_2`|Step 2: <br>Follow the deposit instructions: <br>Please select the crypto token first. <br> Or <br> Please send any amount of {token} to the following address and you will receive an equal amount of SWAP.{token} in the @{username} account once the transaction has received the required number of confirmations on the external chain.|
|`DONE`|after clicking "Submit" - redirect to HiveSigner and in broadcast we sent record about deposit instruction to write it in blockchain, and after that show in account-history in HIVE ENGINE WALLET <br>![2022-03-01_13-36](https://user-images.githubusercontent.com/67378322/156162401-800d9d5b-3c8f-48ef-8836-678f6dfe1ddc.png)|
|`CONTINUE`| instead of `DONE` button for Hive and HBD we have "Continue", after clicking, redirect to Transfer with filled fields|
|`CANCEL`|button to cancel transaction and close the modal window|


ACCOUNT: BLURT BTS EOS GOLOS HBD HIVE SBD STEEM ENG TLOS WAX |11
ADDRESS: BTC BCH DOGE LTC SWIFT |5
|||
|--|--|
||STEP_2 For tokens with account and memo |
|`ACCOUNT`|"Account" blocked field with specific username|
|`MEMO`|"Memo (required field):" blocked field with specific memo|
|`MEMO_NOTE`|Attention: Failure to specify the memo will result in loss of funds!|
|`COPY`|button to copy content from fields|

|||
|--|--|
||STEP_2 For tokens with address|
|`ADDRESS`|"Address" blocked field with specific Address|
|`QR`|wallet qr code|
|`COPY`|button to copy content|

![2022-03-01_14-32](https://user-images.githubusercontent.com/67378322/156169791-1cbc2593-4c34-4c0e-a318-f6aa7f895c8a.png)
![2022-03-01_14-33](https://user-images.githubusercontent.com/67378322/156169799-d600c9b1-97d7-4558-9010-8ad977a0fb2f.png)

# Withdraw
Functionality to withdraw token from hive and hive engine system.
After clicking on "Withdraw" button, "Withdraw" modal window is opened.

![2022-03-01_15-18](https://user-images.githubusercontent.com/67378322/156176265-0b4620bb-164e-4147-aef3-327cbdfe3e22.png)


|||
|---|---|
|`TITLE`|Withdraw|
|INFO|All crypto withdrawals are processed by Hive-Engine.com. <br>There is a 0.75% fee on withdrawals. <br>Please note that standard network transfer fees will also be subtracted from the amount.<br><br> Where "Hive-Engine.com" - link to https://hive-engine.com/|
|`AMOUNT`|"Withdraw:" field to enter amount|
|`MAX`|button to set max amount that user can swap|
|`CURRENCY`|drop-down to choose the currency that user wants to withdraw. Displays the currencies that user can withdraw|
|`BALANCE`|user balance for the chosen currency <br>Your balance {amount} {currency} <br>{amount} {currency} - clickable, it is as max price what user can send. After clicking, the amount is delivered in the amount field. Cursor - pointer|
|`RECEIVE`|field show amount of token that user will receive|
|`RECEIVE_CURRENCY`|field show currency that user will receive|
|`EST`|Est.amount: {number} {userCurrency(USD, CAD or ...)}|
|`MIN_AMOUNT`|Minimal withdraw amount: 0.0075|
|`ADDRESS`|"Destination address:" can be field to enter address or already filled account name |
|`QR`|for tokens which have address, user can scan qr code via web-camera|
|`NOTE`|Click the button below to be redirected to HiveSinger to complete your transaction.|
|`WITHDRAW`|submit action, redirect to hivesigner|

## Withdraw pairs (hive account)
- WAIV - HIVE
- WAIV - ETH
- WAIV - BTC
- WAIV - LTC
- SWAP.BTC - BTC
- SWAP.ETH - ETH
- SWAP.LTC - LTC
- SWAP.HIVE - HIVE
- SWAP.HBD - HBD
- SWAP.SAVVA - SAVVA

## Withdraw pairs (guest account)
- WAIV - HIVE
- WAIV - ETH
- WAIV - BTC
- WAIV - LTC

Additional warning for BTC: Minimum withdrawal amount: 0.01 SWAP.BTC

### Additional information 
* wallet / QR scanner - in Bitcoin ATM, the QR code often contains information not only about the address, but also about the currency and the amount. These parameters must be imported into the dialog and the amount to be sent must be correctly recalculated [3486](https://github.com/Waiviogit/waivio/issues/3486)
* first complex withdraw operation WAIV > LTC (3 steps written in one json). As development progresses, more options will appear in the Withdraw dialog (HIVE, BTC, ETH). https://github.com/Waiviogit/waivio/issues/3804
* Add validation for withdraw to BTC, if receive amount is less than 0,01 BTC block withdraw button [#4936](https://github.com/Waiviogit/waivio/issues/4936)
* [wallets / HIVE] simplified HIVE withdrawal for guests via Blocktrades needs to be rewritten to simpleswap.io or similar service due to Blocktrades Exchange closing on June 30, 2023 [#5523](https://github.com/Waiviogit/waivio/issues/5523)
* Save hive delegation to our database [#6467](https://github.com/Waiviogit/waivio/issues/6467)

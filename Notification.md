## Page

|||
|--|---|
|`TITLE`|Notifications(settings)<br>___<br><br> Where "settings" link to https://www.waivio.com/notification-settings |
|`DESCRIPTION`|You can now receive instant mobile notifications via the Telegram app when someone replies to or re-blogs your post on Hive, mentions you, follows you, transfers funds to you, and so on. <br> <br>Open the Telegram chart with @WaivioNotificationsBot and enter the Hive usernames to subscribe.|
|`LIST`|list of notifications|

![2021-09-17_16-20](https://user-images.githubusercontent.com/67378322/133789645-ab350b87-bda6-4725-b0bd-f1e37849bf86.png)

## Notification_types
Notification types - notifications that are displayed. They come from the back. Both the back (telegram) and the front (bell) are responsible for notifications. Expected Result: The notification came in a bell.

|||
|--|---|
|TRANSFER_FROM_SAVINGS: <br>'transfer_from_savings'|<ol><li>Open site https://hive.blog/</li><li>Login</li><li>Click on the user's avatar in the header![2020-08-18_13-38](https://user-images.githubusercontent.com/67378322/133997086-a4b13ed6-2052-475e-a91b-1e50f741631f.png)</li><li>Click on Wallet</li><li>Click on drop-down in "Savings"![2020-08-18_14-19](https://user-images.githubusercontent.com/67378322/133997210-a6dcb727-4b43-437f-b1e5-0aa78d91aca7.png)</li><li>Click on "Withdraw Hive"</li><li>In the "Amount" field, enter the amount of Hive</li><li>Confirm actions</li></ol> <br>__________<br>*_No notification should come_|
|ACCOUNT_WITNESS_VOTE: <br>'account_witness_vote'|<ol><li>Go to https://hive.blog/</li><li>Select the "Witnesses" tab![2020-09-05_11-35](https://user-images.githubusercontent.com/67378322/134000379-ccfcebc0-91b6-49b6-8414-876981126a46.png)</li><li>Click on the arrow in the 1st column![2020-09-05_11-37](https://user-images.githubusercontent.com/67378322/134000516-770a9f07-eb0e-4a6e-b300-a626218f076d.png)</li><li>Confirm actions</li><li>The notification came to the witness</li></ol><br>______<br>*_The notification comes to the witness.In order to check, you need access to the Witness, but we do not have it)_|
|TRANSFER_TO_VESTING: <br>'transfer_to_vesting'|This is power up.<ol><li>Go to the Wallet tab</li><li>Click on Power Up</li><li>Enter quantity</li><li>Click Continue</li><li>Confirm actions</li><li>A notification came in the bell</li></ol><br>______<br>Example: sor31 sent to sor31 0.001 HIVE|
|RESTAURANT_STATUS: <br>'restaurantStatus'|This is status-change. When canceling the reservation by the sponsor, the contractor. We receive notifications that the campaign status has changed.|
|ACTIVATE_CAMPAIGN: <br>'activateCampaign'|After activating the campaign, a notification is received. Notification is received by: object followers (primaries) and sponsor's followers. Link to Earn Global or Local pages and campaigns are opened, secondary cards for a campaign are displayed, and the sponsor has already chosen. <br>______<br>Example: sor31 launched a new campaign for Dark place|
|WITHDRAW_VESTING: <br>'withdraw_vesting'|To check, you must first do 'transfer_from_savings', if in the "Savings" item is 0.000, and if more than 0.000, start from item 5.<ol><li>https://wallet.hive.blog/@{username}/transfers</li><li>Enter quantity</li><li>Send (→ confirm all actions)![2020-09-05_11-23](https://user-images.githubusercontent.com/67378322/134001644-bf718623-9639-4e43-b7e5-c554d08424f9.png)</li><li>The amount sent appears in the "Savings" item</li><li>Click on the arrow in the "Savings"</li><li>Click on "Withdraw Hive"![2020-09-05_11-27](https://user-images.githubusercontent.com/67378322/134001726-23eb12a3-6441-4213-acee-3fb9382559b9.png)</li><li>Send (→ confirm all actions)</li><li>The bell received a notification</li></ol><br>__________<br>Example: Account wiv01 initiated a power down on the Saving account to wiv01|
|SUSPENDED_STATUS: <br>'suspendedStatus'|Notification that the campaign has expired. The campaign is not available for reservation.|
|CAMPAIGN_MESSAGE: <br>'campaignMessage'|These notifications notify the sponsor that the user has posted a comment on the reserved campaign.<ol><li>The contractor has reserved the campaign</li><li>Sent a message from the Reserved or History tab</li><li>The sponsor of this campaign has received a notification</li></ol><br>__________<br>When a user asks a question from the reservation, the sponsor should receive a notification ({username} asked about {campaignname}). The link should lead to Messages with this discussion.|
|CHANGE_PASSWORD: <br>'changePassword'|<ol><li>Open site https://hive.blog/</li><li>Login</li><li>Click on the user's avatar in the header</li><li>Click on Wallet</li><li>Click on the user's avatar in the header</li><li>Click on "Change Password"</li><li>Enter "CURRENT PASSWORD"</li><li>Click on the button to generate a new password</li><li>Copy the generated password to the appropriate field</li><li>Confirm checkboxes in checkboxes</li><li>Click on the "Update Password" button</li><li>Confirm actions</li><li>A notification was sent to the waivio account where the password was changed</li></ol>|
|TRANSFER_FROM: <br>'transferFrom'|Will come to the sender that he sent the transaction <ol><li>Log in as hive user on waivio</li><li>Go to the "Wallet" tab</li><li>Click on the "Transfer" button</li><li>Find the user to whom the transaction will be sent</li><li>Enter quantity</li><li>Choose a currency, write a message (if necessary)</li><li>Confirm actions</li></ol><br>______<br>Example: <br>wiv01 transferred 0.001 HIVE to sor31 (it comes in a telegram)<br>You transferred 0.001 HIVE to sor31 (it's in the bell)|
|REJECT_UPDATE: <br>'rejectUpdate'|<ol><li>User added an update to the object page</li><li>Another user has rejected![2020-09-05_11-59](https://user-images.githubusercontent.com/67378322/134003537-36d02469-5d27-464b-adf8-9afe03d9b9b8.png)</li><li>The user who added this update received a notification</li></ol>|
|STATUS_CHANGE: <br>'statusChange'|= RESTAURANT_STATUS: 'restaurantStatus'|
|CLAIM_REWARD: <br>'claimReward'|Notification of the withdrawal of reward to the card <ol><li>Log in as hive user on waivio</li><li>Go to the "Wallet" tab</li><li>Click on the "Claim rewards" button</li><li>Confirm actions</li></ol> Or you can through https://hive.blog/ the "Wallet" tab there will be a button to withdraw money|
|MY_COMMENT: <br>'myComments'|<ol><li>Add a comment under the post</li><li>Received a notification</li></ol> <br>____<br> Example: <br> wiv01 write a comment <br>You commented post|
|POWER_DOWN: <br>'power_down'|This is power down.<ol><li>Go to the Wallet tab</li><li>Click on Power Up</li><li>Enter quantity</li><li>Click Continue</li><li>Confirm actions</li><li>A notification came in the bell</li></ol> <br>_________<br> Example: wiv01 initiated PowerDown on 0.001 HIVE|
|FILL_ORDER: <br>'fillOrder'|<ol><li>Open site https://hive.blog/</li><li>Login</li><li>Go to the "Wallet" tab</li><li>In the context menu, select the "Currency market" tab (https://wallet.hive.blog/market)</li></ol> The user will receive notifications about the purchase and sale of Hive in waivio |
|TRANSFER: <br>'transfer'|One user forwarded the transaction to the second. The second received a notification <br>____<br> Example: wiv01 transfered 0.001 HIVE to sor31|
|COMMENT: <br>'comment'|Other users leave comments under the posts. The author of the post receives a notification <br>____<br> Example: wiv01 commented post on you post|
|MENTION: <br>'mention'|You can mention another user in posts, comments. The author of the post receives a notification|
|MY_POST: <br>'myPost'|After the post is published, a notification is received if in Settings, Notifications - there is a checkmark on the corresponding item)|
|MY_LIKE: <br>'myLike'|After the user likes, he will receive messages (if in Settings, Notifications - there is a check mark on the corresponding item)|
|REPLY: <br>'reply'|Reply to comment|
|LIKE: <br>'like'|The author of the post receives a notification, but the fact that they liked his post|
||`BELL_NOTIFICATIONS`|
|BELL_REBLOG: <br>'bellReblog'|After clicking the "Follow" button on another user's page. There is a bell![2020-09-05_12-23](https://user-images.githubusercontent.com/67378322/134005738-fbd0b25e-76cc-4edf-ae98-070eeb919991.png) <br>After clicking on it, you will receive a notification that the user has made a re-blog post|
|BELL_FOLLOW: <br>'bellFollow'|After clicking the "Follow" button on another user's page. There is a bell. After clicking on it, you will receive a notification that the user has subscribed to another user|
|BELL_POST: <br>'bellPost'|After clicking the "Follow" button on another user's page. There is a bell. After clicking on it, you will receive a notification that the user wrote a post <br>_________<br>Bell notifications / Posts if bell is selected, then we report only about new posts of this user (no comments), text: "New post by [username]: [postTitle]", for example: New post by grampo: Ichiro Restaurant Review|

To make sure that notifications come from the backend. You need to open Network in the developer console → select WS (since notifications come via socket) → request → Messages 
![2020-09-07_10-43](https://user-images.githubusercontent.com/67378322/134006125-d276256d-0e4e-449c-af27-11931bb6ae9f.png)

Telegram bot link https://web.telegram.org/#/im?p=@WaivioNotificationsBot

***
## Additional information
* [#3065](https://github.com/Waiviogit/waivio/issues/3065) - the notification text when deactivating the campaign should be "pacific.gifts has deactivated the campaign for Catch Kitchen and Bar".
* after clicking on notification in bell, notification window should close.
* [threads / notification] Add notifications for newly published threads, if a user activates the notification bell on objects. [#6031](https://github.com/Waiviogit/waivio/issues/6031) {username} published thread to {object}
* Fix text for notification if another user mentions the user in a comment [#6223](https://github.com/Waiviogit/waivio/issues/6223)
* [notification / user threads] add notification and checkbox to Notifications for threads by followed users [#6313](https://github.com/Waiviogit/waivio/issues/6313)
* [notifications / campaign] When you click on the notification about the launch of a new rewards campaign, you need to filter the result by sponsor. It is clear that one sponsor can also have many campaigns, but this filter will help narrow the selection. [#6469](https://github.com/Waiviogit/waivio/issues/6469)
* [telegram / errors] Send a notification to Telegram (Waivio Notifier) about posts that are not displaying correctly [#7066](https://github.com/Waiviogit/waivio/issues/7066)
* [social.gifts / notifications] coffee.time received a notification that the site hosting is ending soon. And there was a credit deposit made and it still has a year ahead. [#7380](https://github.com/Waiviogit/waivio/issues/7380)
* [judges / notification] Add a notification to the bell and Telegram to inform the user that they have been added as a judge to a campaign. [#7729](https://github.com/Waiviogit/waivio/issues/7729)
* [notifications / telegram] Improve the formatting of the notification window, add a grayed-out instruction to Enter Hive account(s) in chat, and change the link to https://t.me/WaivioNotificationsBot?start [#7982](https://github.com/Waiviogit/waivio/issues/7982)
* [suspended / notification] Improve the warning message about site payment expiration. [#7308](https://github.com/Waiviogit/waivio/issues/7308)
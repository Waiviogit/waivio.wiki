Notification Settings - page for setting up notifications that will be sent to the user. Notifications from active checkboxes will be sent to the bell and telegram of the bot.

|||
|--|---|
|`TITLE`|Notification Settings|
|`BLOCK_TITLE`|Instant mobile notifications:|
|`DESCRIPTION`|You can now receive instant mobile notifications via the Telegram app when someone replies to or re-blogs your post on Hive, mentions you, follows you, transfers funds to you, and so on.<br><br>Open the Telegram chart with @WaivioNotificationsBot and enter the Hive usernames to subscribe.|

||**CHECKBOXES**|
|-|-|
|`COM_ACTION`|**Community actions:**<ul><li>Likes</li><li>Re-blogs</li><li>Replies</li><li>Mentions</li><li>Downvotes</li><li>Follow</li><li>Status changed</li><li>Activation campaign</li><li>[Claimed object updates](https://github.com/Waiviogit/waivio/issues/5221)</li><li>[Group ID control](https://github.com/Waiviogit/waivio/issues/5221)</li></ul>|
|`WALLET`|**Wallet transactions:** <ul><li>Incoming transfers (min. amount: {number} USD)</li><li>Internal market (HIVE/HBD conversions)</li><li>Power ups</li><li>Claimed rewards</li></ul>|
|`MY_ACTIONS`|My actions: <ul><li>My posts</li><li>My comments</li><li>My likes</li></ul>|
|`SECURITY`|**Security alerts (always on):** <ul><li>Outgoing transfers, power downs, withdrawals from savings, delegations, password recovery requests, recovery address changes, app authorizations</li></ul>|

Where {number} - input field. 
And `SECURITY` - blocked.

By default, active checkboxes:
* Likes
* Re-blogs
* Replies
* Mentions
* Follow
* Status changed
* Activation campaign
* Incoming transfer
* Internal market
* Power ups
* `SECURITY`

![2021-09-21_15-51](https://user-images.githubusercontent.com/67378322/134173694-a37a0db7-c7d2-473f-9e5c-6958872324db.png)
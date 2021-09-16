Main task - https://github.com/Waiviogit/waivio/issues/2197

> Authors match bot monitors the publication of new posts by the specified authors and, after 5 minutes, votes for them if the Voting Power at that moment is not less than the specified one (upvote mana). This parameter is different for each author.


The strength of the voice can range from + 0.1% to + 100% (max upvote).

This bot does not vote for comments or re-blogs.

Authors match bot has its own authorization (so as not to conflict with Sponsors match bot).

So far, the bot is limited to only positive votes. In order not to publish votes with a small value, it makes sense to estimate the weight of the vote and if it is less than 0.01 HBD (1 cent), then ignore it.

Authorization like a sponsored match bot https://github.com/Waiviogit/waivio/wiki/Match-bot-(Sponsor)#how-to-become-a-match-bot

## Page
|Element|Description|
|---|--|
|`TITLE`|Authors match bot|
|`SWITCH`|switch for authorization match bot. If it is red, then the bot is inactive, if green is active |
|`DESCRIPTION`|The Authors match bot automatically upvotes posts published by the specified authors. It does not upvote comments or re-blogs. <br><br> For each author, please specify the upvoting power in the range from +1% to +100% (maximum upvote). Actual value of the upvote depends on the current upvoting mana on the account at the time of the action.<br><br> Important: The Authors match bot only publishes upvotes with estimated value of 0.01 HBD or more.<br><br> Votes will be processed as long as the mana (voting power) on the account remains above the threshold as specified for each author.<br><br>**Match bot service fee:** To support the community, one 100% vote per day will be used to upvote a qualifying post published via Waivio.com. One daily vote pays for both Authors and Curators match bots.|
|`AUTH_BLOCK`|The Authors match bot requires authorization to distribute votes on your behalf: Authorize now <br> The authorization is completed via HiveSigner and can be revoked at any time. <br> <br> **Disclaimer:** The Authors match bot service is provided on as-is / as-available basis.|
|`LINK`| link for authorization https://github.com/Waiviogit/waivio/wiki/Match-bot-(Sponsor)#how-to-become-a-match-bot|
|`ADD`| button "Add author" for adding authors, after clicking the modal window "Add new author" opens|


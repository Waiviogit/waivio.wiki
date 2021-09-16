Main task - https://github.com/Waiviogit/waivio/issues/2197

> Authors match bot monitors the publication of new posts by the specified authors and, after 5 minutes, votes for them if the Voting Power at that moment is not less than the specified one (upvote mana). This parameter is different for each author.


The strength of the voice can range from + 0.1% to + 100% (max upvote).

This bot does not vote for comments or re-blogs.

Authors match bot has its own authorization (so as not to conflict with Sponsors match bot).

So far, the bot is limited to only positive votes. In order not to publish votes with a small value, it makes sense to estimate the weight of the vote and if it is less than 0.01 HBD (1 cent), then ignore it.

https://user-images.githubusercontent.com/42100432/112208269-68f34380-8bd5-11eb-9871-09117daa31db.png

Authorization like a sponsored match bot https://github.com/Waiviogit/waivio/wiki/Match-bot-(Sponsor)#how-to-become-a-match-bot


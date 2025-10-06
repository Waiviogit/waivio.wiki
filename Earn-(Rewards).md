| Hive-user | Guest-user | 
|-----------|---------|
| **Rewards:**_______________ | _______________________|
| [Global](https://github.com/Waiviogit/waivio/wiki/Global) | [Global](https://github.com/Waiviogit/waivio/wiki/Global)  |
| [Local](https://github.com/Waiviogit/waivio/wiki/Local) | [Local](https://github.com/Waiviogit/waivio/wiki/Local) |
| [Reserved](https://github.com/Waiviogit/waivio/wiki/Reserved) | [Reserved](https://github.com/Waiviogit/waivio/wiki/Reserved) |
| [Receivable](https://github.com/Waiviogit/waivio/wiki/Receivable) | [Receivable](https://github.com/Waiviogit/waivio/wiki/Receivable) |
| [History](https://github.com/Waiviogit/waivio/wiki/History) | [History](https://github.com/Waiviogit/waivio/wiki/History) |
| **Campaigns:** _____________| _______________________|
| [Create](https://github.com/Waiviogit/waivio/wiki/Create-(Campaign)) | [Reports](https://github.com/Waiviogit/waivio/wiki/Reports) |
| [Manage](https://github.com/Waiviogit/waivio/wiki/Manage-(Campaign)) |
| [Payable](https://github.com/Waiviogit/waivio/wiki/Payable) |
| [Reports](https://github.com/Waiviogit/waivio/wiki/Reports) |
| [Reservation](https://github.com/Waiviogit/waivio/wiki/Reservations) |
| [Messages](https://github.com/Waiviogit/waivio/wiki/Messages) |
| [Fraud detection](https://github.com/Waiviogit/waivio/wiki/Fraud-detection) ||
| [Blacklist](https://github.com/Waiviogit/waivio/wiki/Blacklist) |
| **Referrals:** _____________| _______________________|
| [Details](https://github.com/Waiviogit/waivio/wiki/Details)||
| [Instructions](https://github.com/Waiviogit/waivio/wiki/Instructions)||
| [Status](https://github.com/Waiviogit/waivio/wiki/Status)||
| **Match bots:** _____________| _______________________|
| [Authors](https://github.com/Waiviogit/waivio/wiki/Authors-match-bot)||
| [Curators](https://github.com/Waiviogit/waivio/wiki/Curators-match-bot)||
| [Sponsors](https://github.com/Waiviogit/waivio/wiki/Sponsors-match-bot)||





After clicking on “-” - the list is collapsed.

After clicking on the "+" - the list expands.

When an item is selected, the text is highlighted in orange.

An unauthorized user only sees Global and Local tabs.

![image](https://user-images.githubusercontent.com/67378322/225235263-7634f51a-99b9-43f1-aea3-9fe036101e60.png)

"Global" / "Local", "Reserved" tabs are opened on the basis of priority. So after clicking on the Rewards tab, it opens:
- Reserved - if there is a reservation;
- Global - if there is no reservation.

***
## Additional documents:

[- About modal windows for Rewards](https://github.com/Waiviogit/waivio/wiki/Modal-windows-(Rewards))

[- Reward cards](https://github.com/Waiviogit/waivio/wiki/Rewards-cards)

[- Campaign statuses](https://github.com/Waiviogit/waivio/wiki/Campaign-status)

[- MAP & FILTERS ](https://github.com/Waiviogit/waivio/wiki/MAP-&-FILTERS)
***
## Additional information
- when a user makes a reservation, the sponsor receives 2 standard notifications, but should receive one special: "[username] made reservation for [primary object]". [#4754](https://github.com/Waiviogit/waivio/issues/4294)
- [reward / submit] similar to dining.gifts, rewards cards on Waivio.com should also have Submit dish/product/book photos as their main option. At the same time, both Submit and Reserve and Details are sent to the same confirmation screen. At the end there are three options - Cancel, Submit, Reserve. Submit immediately makes a reservation and opens the editor. [#4754](https://github.com/Waiviogit/waivio/issues/4754)
- [earn / global] in Global mode, the map is not needed, and it also makes sense to limit the list of sponsors to those who have global campaigns. [#4945](https://github.com/Waiviogit/waivio/issues/4945)
- [rewards / global] 1. divide rewards into global and local (with GPS fix), and replace the previous selector all / eligible with 2. Eligible filter with one show all rewards option. All logged in users are always shown eligible rewards, and only if they select the all option will they see all rewards. Anonymous see all by default. [#4654](https://github.com/Waiviogit/waivio/issues/4654)
- [reward / reserve] when a sponsor tries to reserve rewards for their own campaigns, the message should be: It is not possible to reserve your own campaign. [#4933](https://github.com/Waiviogit/waivio/issues/4933)
- [campaign / create] add the Campaign reach (Local / Global) parameter so that you can separate local campaigns from global ones [#4758](https://github.com/Waiviogit/waivio/issues/4758)
- [earn / global] the first time you open Earn, it should open either Reserved (if any) or Global (now opening Local). [#4944](https://github.com/Waiviogit/waivio/issues/4944)
- [rewards / eligible] if the user does not have any eligible reward, then show the message: There are no rewards available for you to claim at this moment. [#4764](https://github.com/Waiviogit/waivio/issues/4764)
- [rewards / cards] Rename the Submit dish photos button to Submit photos - the object type can be omitted, otherwise the label will be too long in the case of product or restaurant. [#4843](https://github.com/Waiviogit/waivio/issues/4843)
- [beta / map] on the map in Earn, the geolocation refinement requests permission to access the GPS sensor. On Beta, the position is determined by IP, but it still makes sense to request access to the GPS sensor for clarification. [#4619](https://github.com/Waiviogit/waivio/issues/4619)
- [cards / format] remove object weight from cards [#4986](https://github.com/Waiviogit/waivio/issues/4986)
- [rewards / create] today the secondary object is mandatory. It must be optional and campaigns can be created with for one object (one link, etc.) [#4756](https://github.com/Waiviogit/waivio/issues/4756)
- [payable / self] it is impossible to pay yourself on Hive Engine, and therefore we have introduced a number of restrictions (the sponsor does not see his own campaigns, etc.). But situations still arise (beneficiary payments). Apparently, it will be easier to simply not show payments to yourself, and restore everything else. [#5049](https://github.com/Waiviogit/waivio/issues/5049)
- [mute / campaign] Improve mute: When a user mutes a sponsor, they should no longer see the sponsor's campaigns across all sections (e.g., Earn, objects page, etc.). [#6591](https://github.com/Waiviogit/waivio/issues/6591)
- [rewards / recipes] on recipes mention campaign sends to intermediate selection of rewards, although it should have immediately "Mention now!" by analogy with goods. Check in other places. (If a campaign has only one object (the same for both primary and secondary), we will display it as secondary.) [#7502](https://github.com/Waiviogit/waivio/issues/7502)
- [publish / warning] Add warning text to the "This review meets all the technical requirements ..." modal window. [#7731](https://github.com/Waiviogit/waivio/issues/7731)
- [campaigns / hashtag] when the campaign condition is to include a hashtag, then in the conditions you need to write "Include hashtag #.....", and not "Link to..." [#7856](https://github.com/Waiviogit/waivio/issues/7856)
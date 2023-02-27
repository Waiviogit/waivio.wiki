| Hive-user | Guest-user | 
|-----------|---------|
| **Rewards:**_______________ | _______________________|
| [All](https://github.com/Waiviogit/waivio/wiki/All) | [All](https://github.com/Waiviogit/waivio/wiki/All)  |
| [Eligible](https://github.com/Waiviogit/waivio/wiki/Eligible) | [Eligible](https://github.com/Waiviogit/waivio/wiki/Eligible) |
| [Reserved](https://github.com/Waiviogit/waivio/wiki/Reserved) | [Reserved](https://github.com/Waiviogit/waivio/wiki/Reserved) |
| [Receivables](https://github.com/Waiviogit/waivio/wiki/Receivables) | [Receivables](https://github.com/Waiviogit/waivio/wiki/Receivables) |
| [History](https://github.com/Waiviogit/waivio/wiki/History) | [History](https://github.com/Waiviogit/waivio/wiki/History) |
| **Campaigns:** _____________| _______________________|
| [Create](https://github.com/Waiviogit/waivio/wiki/Create-(Campaign)) | [Reports](https://github.com/Waiviogit/waivio/wiki/Reports) |
| [Manage](https://github.com/Waiviogit/waivio/wiki/Manage-(Campaign)) |
| [Payables](https://github.com/Waiviogit/waivio/wiki/Payables) |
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

An unauthorized user only sees All tab

![2020-09-25_11-13](https://user-images.githubusercontent.com/67378322/111152074-feb91e00-8598-11eb-8966-d31772f072c0.png)

"All", "Eligible", "Reserved" tabs are opened on the basis of priority. So after clicking on the Rewards tab, it opens:
- Reserved - if there is a reservation
- Eligible - if there is no reservation, but there are available campaigns for reservation
- All - if there are no reservations, and if there are no campaigns available for reservation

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
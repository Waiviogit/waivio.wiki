Contents:
* [Reservation modal window](https://github.com/Waiviogit/waivio/wiki/Modal-windows-(Rewards)#reservation-modal-window)
* [Reservation modal window after booking a campaign, in order to write a review](https://github.com/Waiviogit/waivio/wiki/Modal-windows-(Rewards)#reservation-modal-window-after-booking-a-campaign-in-order-to-write-a-review)
* [Release reservation modal window](https://github.com/Waiviogit/waivio/wiki/Modal-windows-(Rewards)#release-reservation-modal-window)

***


# Reservation modal window
The modal window for reservation opens after clicking on the "Reserve" button in the card, if the user is authorized.
![2020-09-25_16-28](https://user-images.githubusercontent.com/67378322/115844595-a6dbc580-a428-11eb-9d08-e775509d7078.png)



|Element|Description|
|---|---|
|`TITLE`|We seek honest reviews!|
|`BUTTON TO CLOSE`|button to close the modal window|
|`TITLE ABOUT REWARD`|Reward for reviews|
|`EARN`|Earn {number} USD|
|`WAIVIO SPONSOR’S NAME`|{sponsorName} (Sponsor) |
|`WAIVIO SPONSOR’S ADDRESS`|@{sponsorName}|
|`TOTAL PAID`|	Total paid (liquid):<br>{number} HIVE (100%)|
|`USER ELIGIBILITY REQUIREMENTS`|**User eligibility requirements:** <br>Only users who meet all eligibility criteria can participate in this rewards campaign.<br>* Minimum Waivio expertise: {number} <br>* Minimum number of followers:  {number} <br>* Minimum number of posts:  {number} <br>* Have not received a reward from {sponsorName} for reviewing {primaryObject} in the last 15 days and does not have an active reservation for such a reward at the moment. <br>* User account is not blacklisted by {sponsorName} or referenced accounts. <br><br> "Have not received a reward ..." item is displayed if the sponsor specified an eligible period when creating - that is, the frequency of booking by one user of the campaign in a certain period. All items with asterisks are checkboxes that are filled in automatically depending on the user|
|`POST REQUIREMENTS`|**Post requirements:**<br>For the review to be eligible for the award, all the following requirements must be met: <ol><li>Minimum {number} original photos of {secondaryObject};</li><li>Link to {secondaryObject};</li><li>Link to {primaryObject};</li><li>[special requirements of the sponsor];</li></ol><br>Sponsor reserves the right to refuse the payment if review is suspected to be fraudulent, spam, poorly written or for other reasons as stated in the agreement.|
|`REWARD`|**Reward:**<br>The amount of the reward is determined in HIVE at the time of reservation. The reward will be paid in the form of a combination of upvotes (Hive Power) and direct payments (liquid HIVE). Only upvotes from registered accounts (@{sponsorName}) count towards the payment of rewards. The value of all other upvotes is not subtracted from the specified amount of the reward.|
|`LEGAL`|**Legal:**<br>By making the reservation, you confirm that you have read and agree to the Terms and Conditions of the Service Agreement <br><br>* ”Terms and Conditions of the Service Agreement“- link to https://waiviodev.com/object/xrj-terms-and-conditions/page|
|`CANCEL`|button "Cancel" for canceling the reservation and closing the modal window|
|`RESERVE`|reservation button. After clicking, a secondary object reservation card opens in the Reserved tab (automatic transition).|
|`PERIOD`|number of days of reservation|

![2021-04-23_11-40](https://user-images.githubusercontent.com/67378322/115844703-c4a92a80-a428-11eb-9764-62f28fe81ab6.png)


***
# Reservation modal window after booking a campaign, in order to write a review

|Element|Description|
|---|---|
|`TITLE`|We seek honest reviews!|
|`BUTTON TO CLOSE`|button to close the modal window|
|`TITLE ABOUT REWARD`|Reward for reviews|
|`EARN`|Earn {number} USD|
|`WAIVIO SPONSOR’S NAME`|{sponsorName} (Sponsor) |
|`WAIVIO SPONSOR’S ADDRESS`|@{sponsorName}|
|`TOTAL PAID`|	Total paid (liquid):<br>{number} HIVE (100%)|
|`POST REQUIREMENTS`|**Post requirements:**<br>For the review to be eligible for the award, all the following requirements must be met: <ol><li>Minimum {number} original photos of {secondaryObject};</li><li>Link to {secondaryObject};</li><li>Link to {primaryObject};</li><li>[special requirements of the sponsor];</li></ol><br>Sponsor reserves the right to refuse the payment if review is suspected to be fraudulent, spam, poorly written or for other reasons as stated in the agreement.|
|`CANCEL`|button "Cancel" for canceling the reservation and closing the modal window|
|`WRITE REVIEW`|button "Write review" to go to the editor, to write a review|
|`PERIOD`|number of days of reservation|

* After clicking on the button for writing a review, the editor opens where the title "Review: {primaryObject}, {secondaryObject}" is pulled up, and the objects for which the review is written

![2021-04-23_13-09](https://user-images.githubusercontent.com/67378322/115857667-9fbbb400-a436-11eb-9c33-d731c77889b0.png)

# Release reservation modal window
The modal window to confirm the action of canceling the reservation. After canceling, the campaign is displayed as available to the user again
|Element|Description|
|---|---|
|`TITLE`|Release reservation|
|`BUTTON TO CLOSE`|button to close the modal window|
|`QUESTION`|Do you want to release this reservation?|
|`CANCEL`|button "Cancel" for canceling the reservation and closing the modal window|
|`OK`|button to confirm the action|

![2021-06-03_13-43](https://user-images.githubusercontent.com/67378322/120632510-b7447e80-c471-11eb-82c9-b0f8f9fd6eb8.png)


***
- if the user does not meet some of the reward reservation requirements, then the entire condition must be highlighted in a bright color to attract attention (people do not notice the checkbox status). [#2872](https://github.com/Waiviogit/waivio/issues/2872)

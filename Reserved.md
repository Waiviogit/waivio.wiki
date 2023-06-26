[#3431](https://github.com/Waiviogit/waivio/issues/3431)

The campaign cards reserved by the user are displayed.

![image](https://user-images.githubusercontent.com/67378322/223233714-238a0520-84b6-428f-8637-56a0fe377ec1.png)
Campaigns with the status: `active`, `onHold` are displayed.

# Reserved card
the reservation card is similar to displaying the secondary card of the object, the difference is in the footer of the object.
|Element|Description|
|-------|----------|
|`TITLE`| title "Reward for reviews"|
|`EARN`| information about the rewards for the review. How much will the performer of the campaign receive for the review. The price is in dollars.
|`USERNAME`| username who is the sponsor of the campaign, after clicking - the sponsor page is opened |
|`WAIVIO_USERNAME`| username on waivio, after clicking - the object page is opened|
|`AVATAR`| object avatar. If the object's secondary does not have an avatar, then the parent's avatar is pulled by default. After clicking - the object page is opened |
|`PRIMARY_NAME`| parent's name. If present, it displays above the object name, in gray letters. After clicking - the object page is opened |
|`NAME`| object name, after clicking - the object page is opened |
|`WEIGHT`| object weight. А tooltip is displayed on hover "Total payout for all related posts in USD, without bidbots and upvote services" |
|`RATING`| object rating. There is an opportunity to vote on stars |
|`OBJECT_TYPE`| object type. Not clickable|
|`PRICE`| object price. Not clickable|
|`TAGS`| object tags. Display the 2 with the highest weight. Not clickable |
|`ADDRESS`| object address. Not clickable |
|`TITLE_OR_DESCRIPTION`| if the object has a title, then it is displayed, if there is no title, but there is a description, the description is displayed. If there is no title and description, nothing is displayed. Not clickable |
|`HEART`|button to add the object to the user's shop|
|`PERIOD`| text about the number of days of reservation: "Reserved - {number} days left"
|`COMMENT_BUTTON`| button to show / hide comments with a counter
|`SUBMIT_PHOTOS`| "Submit photos" button for writing a review. After clicking, the editor opens. Where the title: "Review: {primary object}, {secondary object}" field has already been filled in and links to objects have been added|
|`THREE_DOTS`| three dots button for additional menu. | 
| | **Menu items** `THREE DOTS`: |
|`VIEW_RESERVATION`| "View reservation" - link to reservation post|
|`RELEASE_RESERVATION`| "Release reservation" - cancellation of the reservation|
|`DECREASE_REWARD`|"Decrease reward" - the user can decrease the reward amount for completing the campaign.|
| `FOLLOW_@{sponsorName}` | after clicking on the item, the user subscribed to the sponsor or if it is already signed - unsubscribed|
| `FOLLOW_{primaryObjectName}` | after clicking on the item, the user subscribed to the primary object or if it is already signed - unsubscribed|
|--------|---------|
| | `COMMENT_BOX`: |
|`COMMENT_BOX`| field for comments. It is an opportunity to correspond between the campaign executor and the sponsor|
|`USER_AVATAR`| user avatar who is the sponsor of the campaign, after clicking - the object page is opened |
|`TEXT_AREA`| field for text. When the cursor is in a field, the field is highlighted in orange|
|`PLUS` | main editor button to add photos, video etc. |
|`SEND`| an arrow icon to send a message. Also, the message is displayed after clicking on the Enter |



# Sorting
* Default - consists of 2 sorts: payouts + proximity. This means that first there is sorting by payouts, and if there are objects with the same payout, then sorting by proximity will be added (that is, the object that is closer to the user will be displayed above). By default.

* payouts - the meaning of which is to calculate which of the Rewards brings max. profit for the index server. If campaign has completed reviews - quantity completed review * reward * processing fees (commissionAgreement). For zero - reward * processing fees (commissionAgreement);

* proximity - for the nearest campaigns;

* amount - amount of reward;

* expiry - the expiration date of the campaign.

![image](https://github.com/Waiviogit/waivio/assets/67378322/48f225c2-53f0-4a9f-9146-ab534721f56c)


# Map
There are search by area, map with reward's marks of the location of the campaign (which is indicated on the object page - Map).

![2021-11-04_16-49](https://user-images.githubusercontent.com/67378322/140335969-da1c7113-f3fa-44d3-9a42-1ab6d5403d88.png)


# Filters 

* Rewards for: reviews - review filter;

* Sponsors - by sponsor.

![2021-03-15_16-41](https://user-images.githubusercontent.com/67378322/111171122-506ba380-85ad-11eb-9263-405aac4899f4.png)



***
Displaying the editor after clicking on "Write review".

![2021-11-04_16-17](https://user-images.githubusercontent.com/67378322/140330150-8409307d-67d2-44f0-b636-91858096c8db.png)

> Everything that is displayed on the card, regulated, edited, added to the object page
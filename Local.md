## General information

**Local** - the page displays all campaigns that are listed in the local category. They are tied to a location.
A campaign's belonging to a local category is specified when creating a campaign.

This page has kind of 2 steps:
1. feed with primary cards;
2. feed with secondary cards for the specific primary card (after clicking on "Earn" button).

The criteria for booking a campaign are specified by the sponsor when creating it.

By default, after clicking Earn, Local tab is opened. 

## Feed with primary cards
The global feed consists of the [primary cards](https://github.com/Waiviogit/waivio/wiki/Primary-card) list.

***
![image](https://user-images.githubusercontent.com/67378322/223223983-2aee83ed-06bc-41db-8f65-9cdc4c6e37bf.png)

***

## Breadcrumbs
1st step: just title - Local rewards

2nd step: "Eligible rewards" or "All rewards", depending on the Eligibility filter checkbox + primary object name.

Primary object name - not clickable.

Eligible/All - clickable, way to return to 1st step with primary cards.

![image](https://user-images.githubusercontent.com/67378322/222450995-61cf38f9-9fe4-4a18-a6a0-1369f48637ff.png)

![image](https://user-images.githubusercontent.com/67378322/222451057-06cfd2a0-0255-44f3-bde9-362325648892.png)



## Sorting
Sorting only for 1st step with primary cards.
Sorting has text - Sorted by:

Default sort - Default.

* Default - consists of 2 sorts: payouts + proximity. This means that first there is sorting by payouts, and if there are objects with the same payout, then sorting by proximity will be added (that is, the object that is closer to the user will be displayed above).

* Payouts - the meaning of which is to calculate which of the Rewards brings max. profit for the index server. If campaign has completed reviews - quantity completed review * reward * processing fees (commissionAgreement). For zero - reward * processing fees (commissionAgreement).

* Amount - sort by amount per campaign (max to min).

* Expiry - sort by campaign expiration date (nearest to farthest).

* Proximity - closest in distance to the user (from nearest to farthest).

![image](https://user-images.githubusercontent.com/67378322/222453811-ad8560a8-bc82-4b04-9abe-c8ba43946a60.png)


## Filters

Filters availability:

* Eligibility: show all rewards - by default inactive, and mean that by default user can see only campaigns that he can execute. If the user clicks on the show all rewards checkbox, he will see all campaigns. Filter presents only on 1st step with primary cards.

* Rewards for: reviews - filter by review type.

* Sponsors - by sponsor.

![image](https://user-images.githubusercontent.com/67378322/222447073-26a4adad-0501-4858-95d7-d25abb7a500e.png)

## Feed with secondary cards
After clicking on "Earn (price) ..." all (available) [secondary cards](https://github.com/Waiviogit/waivio/wiki/Secondary-card)  associated with the primary are opened, is the 2nd step, at the top breadcrumbs (path) are displayed.

![image](https://user-images.githubusercontent.com/67378322/223224247-2a5f6854-b125-4712-b9f5-1c063cdff45d.png)

## An unauthorized user

An unauthorized user can also see this page with all eligibility filter.
![image](https://user-images.githubusercontent.com/67378322/223224472-f9a3ff00-3542-44ce-8612-701abe1f2a9c.png)

## Map
Map depends on user location. Trying to show appropriate campaign for user location.
Reward icons are displayed on the map.
|||
|--|--|
|`TITLE`|Map|
|`AREA`|Search area button, after clicking, campaign list will be corrected by specific map display|
|`ZOOM_IN`|map zoom in button|
|`ZOOM_OUT`|map zoom out button|
|`FULL_SCREEN`|button to open map in full-screen mode|
|`USER_LOCATION`|button to move the map approximately to the user's location|

![image](https://user-images.githubusercontent.com/67378322/223228008-c0926062-deb4-49ac-b980-a68695fdc1ae.png)
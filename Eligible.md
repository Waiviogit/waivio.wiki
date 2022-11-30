https://github.com/Waiviogit/waivio/issues/3430

All campaigns that the user can reserve are shown.
This tab has 2 steps:
1. show primary cards;
2. show secondary cards for the specific primary card (after clicking on "Earn" button).

The criteria for booking a campaign are specified by the sponsor when creating it.
The tab is similar to [All](https://github.com/Waiviogit/waivio/wiki/All).

The cards of [primary objects (details)](https://github.com/Waiviogit/waivio/wiki/Primary-card) are displayed with all the necessary information: 
* avatar;
* name;
* weight;
* parent;
* rating;
* object type;
* price;
* tags;
* address;
* title or description;
* the button "Earn {price} {currency}" \ "Earn up to {price} {currency}".

***
![2021-11-04_15-14](https://user-images.githubusercontent.com/67378322/140320038-2cae0c81-ab07-46de-9343-e96770f09d5d.png)
***
Breadcrumbs (path, step 2 with secondary cards) + Sorted by:

Default sort - default.

Default - consists of 2 sorts: payouts + proximity.This means that first there is sorting by payouts, and if there are objects with the same payout, then sorting by proximity will be added (that is, the object that is closer to the user will be displayed above).

Payouts - the meaning of which is to calculate which of the Rewards brings max. profit for the index server. If campaign has completed reviews - quantity completed review * reward * processing fees (commissionAgreement). For zero - reward * processing fees (commissionAgreement).

Amount - sort by amount per campaign (max to min).

Expiry - sort by campaign expiration date (nearest to farthest).

Proximity - closest in distance to the user (from nearest to farthest).

The presence of a search by area and a map with marks of the location of the campaign (which is indicated on the object page - Map).

![2021-11-04_15-14_2](https://user-images.githubusercontent.com/67378322/140320042-ca2cbeec-16d5-4eb0-b38b-c9faa2c06ccd.png)

Filters availability:

* Rewards for: reviews - filter by review type

* Sponsors - by sponsor

![2021-03-15_16-41](https://user-images.githubusercontent.com/67378322/111171122-506ba380-85ad-11eb-9263-405aac4899f4.png)

After clicking on "Earn (price) ..." all (available) [secondary objects (details)](https://github.com/Waiviogit/waivio/wiki/Secondary-object)  associated with the primary are opened, the delay of the central feed changes, at the top is displayed breadcrumbs (path).

![2021-11-04_15-14_1](https://user-images.githubusercontent.com/67378322/140320039-7e6dbb5f-8141-4dff-92fa-aac60b503050.png)
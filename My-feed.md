# My Feed:
||**Hive**|
|-|-|
|**Trending**|feed with posts sorted by payouts<br>![2021-09-17_14-28](https://user-images.githubusercontent.com/67378322/133775260-6248789c-dc17-4ffa-bd8c-e58547cbe215.png)|
|**Hot**|feed with posts sorted by comments (posts with the most comments from the top)|
|**New**|feed with posts sorted by time (the newest on top)|
||**Personal**|
|**My feed**|feed with posts from authors and objects to which the user is subscribed|
|**Rewards**|cards with rewards from those sponsors to which the user is subscribed are displayed ([Rewards](https://github.com/Waiviogit/waivio/wiki/My-feed.-Rewards))|
|**Notification**|tab about [notifications](https://github.com/Waiviogit/waivio/wiki/Notification)|

Other news feeds are formed depending on the object and its type to which the user is subscribed.
The name of the object with a counter of new posts for the last day is displayed in the left sidebar.







# Right sidebar "Interesting Objects"

"Interesting Objects" - right sidebar that displays objects that have expertise.

exclude_object_types for interesting objects:
<br>0: "list"
<br>1: "crypto"
<br>2: "indices"
<br>3: "stocks"
<br>4: "currencies"
<br>5: "commodity"
<br>6: "car"
<br>7: "test"
<br>8: "car"
<br>9: "page"
<br>10: "hashtag" - excluded so as not to interrupt restaurants

|Element|Description|
|---|---|
|`TITLE`|Interesting Objects|
|`REFRESH`|button to update the list of objects|
|`NAME`|object name|
|`EXPERTISE`|object expertise|
|`LIST`|a list of 5 objects is displayed|
|`MORE_LINK`|"Discover more objects" link to https://www.waivio.com/discover-objects/hashtag|


***


* when forming the Interesting objects block, you must exclude object types: list, crypto, indecies, stocks, currencies, commodities, car, test, page [#2961](https://github.com/Waiviogit/waivio/issues/2961)

![2021-08-12_09-01](https://user-images.githubusercontent.com/67378322/129145922-fe671e88-0008-4468-8d91-5a2c83c5cced.png)




# Right sidebar "Interesting People"

"Interesting People" - right sidebar that displays people that have expertise.

|Element|Description|
|---|---|
|`TITLE`|Interesting Poeple|
|`REFRESH`|button to update the list of objects|
|`NAME`|username|
|`EXPERTISE`|user expertise|
|`LIST`|a list of 5 users is displayed|
|`MORE_LINK`|"Discover more people" link to https://www.waivio.com/discover|

# My Feed:
||**Hive**|
|-|-|
|**Trending**|feed with posts sorted by payouts<br>![2021-09-17_14-28](https://user-images.githubusercontent.com/67378322/133775260-6248789c-dc17-4ffa-bd8c-e58547cbe215.png) |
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

![2021-12-06_16-52](https://user-images.githubusercontent.com/67378322/144867924-a523e00d-e8e9-4085-a77c-a10fb79c4b0c.png)


***


* when forming the Interesting objects block, you must exclude object types: list, crypto, indecies, stocks, currencies, commodities, car, test, page [#2961](https://github.com/Waiviogit/waivio/issues/2961)

![2021-08-12_09-01](https://user-images.githubusercontent.com/67378322/129145922-fe671e88-0008-4468-8d91-5a2c83c5cced.png)




# Right sidebar "Interesting People"

"Interesting People" - right sidebar that displays people that have expertise and recently wrote posts.

|Element|Description|
|---|---|
|`TITLE`|Interesting Poeple|
|`REFRESH`|button to update the list of objects|
|`NAME`|username|
|`EXPERTISE`|user expertise|
|`LIST`|a list of 5 users is displayed|
|`MORE_LINK`|"Discover more people" link to https://www.waivio.com/discover|

![2021-12-06_16-55](https://user-images.githubusercontent.com/67378322/144868193-5bc14f75-b6d4-4aa1-9244-dc34e2d20d27.png)


***

<br> When you hover over the payouts, a tooltip is displayed with information about potential payout in Hive, HBD, Waiv.
<br> ![2021-12-07_11-18](https://user-images.githubusercontent.com/67378322/145001819-9b6b4f95-5ff9-498d-9d75-617745e4a58e.png) 

After clicking on payout, a modal window is opened 
<br> ![2021-12-07_11-24](https://user-images.githubusercontent.com/67378322/145002408-e66047c6-b154-4196-a4f0-4005c2d5477f.png)
<br> If post is older than 7 days, we display information with author and curators 
<br> ![2021-12-07_11-26](https://user-images.githubusercontent.com/67378322/145002722-45a6a072-7022-4c9d-a0d2-b04e7c3f719e.png) ![2021-12-07_11-28](https://user-images.githubusercontent.com/67378322/145002980-ff4f1123-7a3d-4ef4-98c3-e46f85e744e6.png) 

## Additional information
- Display the newsfeed feed itself (not the review of this item) [#4828](https://github.com/Waiviogit/waivio/issues/4828)
- [home / top] on the main page in the third column, you need to clarify the selection algorithms for interesting objects & people - these subsets should be based on new posts, for example, for the last 2 weeks. Otherwise, there are cases when we advertise users who have not written anything for many years. [#4713](https://github.com/Waiviogit/waivio/issues/4713)
- [feed / hot] Ecency anchor posts should be excluded from the Hot section. In the future, you might think about integrating short messages into Thread as well. [#6812](https://github.com/Waiviogit/waivio/issues/6812)


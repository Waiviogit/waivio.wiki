# Header
[#3011](https://github.com/Waiviogit/waivio/issues/3011)

![2021-09-20_16-35](https://user-images.githubusercontent.com/67378322/134011502-abc514a0-cdb4-4934-ac5f-0b64fde4a857.png)

# Search
- If there is no search string, then 1 dish from one restaurant should be displayed, but if a search or filter is set, then display 3 dishes (with maximum weight) [#3053](https://github.com/Waiviogit/waivio/issues/3053)
- in the map call line, add a parameter that indicates that the left panel should be opened immediately (in this case, the center of the map - taking into account the shift) [#2861](https://github.com/Waiviogit/waivio/issues/2861)

# Filters
- if the filter is enabled, it is important to highlight it in color to remind the user that the results are limited [#3022](https://github.com/Waiviogit/waivio/issues/3022)
- filters are formed from a selection of those objects that fall into the left panel (about 15 objects)

# Quick review submit
[#3047](https://github.com/Waiviogit/waivio/issues/3047)

![2021-09-09_10-21](https://user-images.githubusercontent.com/67378322/132641108-c32d0359-0543-44da-a171-942436f2c5cd.png)
![2021-09-09_10-22](https://user-images.githubusercontent.com/67378322/132641178-af819a5b-bdd9-4f88-94ee-e131222a4c8b.png)



***
By default - https://dining.gifts/map?type=restaurant&showPanel=true&center=49.2268638%2C-123.1288576&zoom=12  URL is opened.
||HEADER|
|--|--|
|`LOGO`|dining.gifts logo|
|`KEY_PHRASE`|Eat out, earn crypto.|
|`REVIEWS`|link to https://dining.gifts/object/mds-dining-gifts/newsFilter/dininggifts-dw09owbl6bh|
|`PARTNERS`|link to https://dining.gifts/object/mds-dining-gifts/page#voy-business-3-0|
|`SIGN_IN`|button to sign in. After clicking, "Sign in" modal window is opened|
|`LANG`|drop-down with supported languages|
|`SEARCH`||
|`NAV_MENU`|Navigation between Restaurant, Dish, Drink, Users. It is an object type. Depends on this, search and map marks are  |
|`QUICK`|"Submit dish photos" button to quick modal window for creating a review|

Search bar depends on the navigation menu, that is, which tab is open. Also, it works like usual search, so user can find an object which on this card, depends on its type (restaurant, dish, drink, user)  
||SEARCH BAR|
|--|--|
|FILTERS||
|CARDS||



### Additional information
- [dining.gifts / users] The map shows messages that have been removed from this restaurant. Obviously, they shouldn't be visible on the restaurant page (that's how it works) or on the map. [#8010](https://github.com/Waiviogit/waivio/issues/8010)
- [dining.gifts / users] In users mode, posts from blocked users are shown. [#8009](https://github.com/Waiviogit/waivio/issues/8009)
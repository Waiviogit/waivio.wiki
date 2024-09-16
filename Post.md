Posts are displayed in the same form throughout the platform waivio (and dining.gifts).
|||
|----|-----|
|`AUTHOR`|post author name|
|`AVATAR`|author avatar|
|`EXPERTISE`|author expertise on waivio|
|`TIME`|time - when the post was published|
|`PLATFORM`|platform through which the post was published|
|`OBJECTS`|objects that are attached to the post. The last 4 are displayed|
|`TITLE`|post title|
|`IMAGE`|post image. The first are displayed|
|`TEXT_PREVIEW`|the part of the text is displayed|
|`LIKE`|button to add like for post. By default, it has gray color, after clicking - orange|
|`LIKE_COUNTER`|the counter displays the number of likes. When a user hover, tooltip is displayed and counter in orange color<br> ![2021-12-07_13-59](https://user-images.githubusercontent.com/67378322/145025292-c7a86cd4-611e-41bb-b444-8a442fc11518.png) <br> А vote less than 0.01 doesn't display. After clicking the modal window is opened with users, the voting power that users have voted on in USD and percent <br> ![2021-12-07_14-32](https://user-images.githubusercontent.com/67378322/145030264-a3072998-4cdc-4c65-a53c-39c4a49a6da1.png)|
|`COMMENTS`|button to expand comments under the post|
|`COMMENTS_COUNTER`|the counter displays the number of comments|
|`REBLOG`|button to share the post on user own page|
|`REBLOG_COUNTER`|the counter displays the number of reblogs. After clicking the modal window is opened with users ![2021-12-07_14-43](https://user-images.githubusercontent.com/67378322/145031241-efe35ee5-97f5-4020-83a2-7fbb17979098.png)|
|`ACTIONS`|<ul><li>Follow {authorName}</li><li>Hide post - the user hides post for himself</li><li>Mute {authorName} - the user muted other user for himself. That user can't be able to see posts (tab Post) and comments (tab Comments) from the muted user.  </li><li>Add to bookmarks</li><li>Flag post - that dislike</li><li>Share to Facebook</li><li>Share to X</li><li>Delete post - user can delete post, but if post doesn't have likes and comments</li><li>Reject rewards - this is only for sponsor with his sponsored posts, he can reject rewards for the review;</li><li>Add {user} to blacklist - this is only for sponsor with his sponsored posts, he can add the user to blacklist;</li></ul>|
|`PAYOUT`|Payout displayed in orange and with waivio icon, when post is available for waiv rewards (post has one of hashtags - waivio, waiv, palnet, neoxian, food). When you hover over the payouts, a tooltip is displayed with information about potential payout in Hive, HBD, Waiv. <br> ![2022-01-13_16-15](https://user-images.githubusercontent.com/67378322/149346290-0cf0e086-6b1c-41b2-a848-d941193e6ae1.png) <br> After clicking on payout, a modal window is opened <br> ![2022-01-13_15-46](https://user-images.githubusercontent.com/67378322/149341646-abcfe49a-5bea-4d3b-ae2a-9a65f0d9d712.png)<br> If post is older than 7 days, we display information with author and curators <br> ![2022-01-13_15-45](https://user-images.githubusercontent.com/67378322/149341644-9ccd0853-6315-4fe7-8d9d-11f4c2b72c26.png)|

We have 3 modes for post:
1. in feed;
2. modal window - after clicking on post in feed;
3. full-screen - after refresh page on modal window mode, or after clicking on full-screen button.

![2021-12-07_13-37](https://user-images.githubusercontent.com/67378322/145022501-e417125b-b0a0-4e59-98a6-0bd6958152f2.png)

When we are publishing review we add "This review was sponsored in part by Waivio Service (@{sponsorName})" via waivio.com and dining.gifts
![2022-03-14_09-44](https://user-images.githubusercontent.com/67378322/158127607-064a750a-57cf-4354-9abe-3aca43a4adf9.png)


Sorting in tooltip and like modal window from the biggest upvoute to the smallest.

![2022-05-20_14-13](https://user-images.githubusercontent.com/67378322/169516611-f7e1d7b7-6a84-4761-891d-7e3f3b9f0502.png)

![2022-05-20_14-14](https://user-images.githubusercontent.com/67378322/169516615-a60dd61e-3068-4692-b4b0-5815f3210a03.png)


## Additional information
- Add the ability to hide posts for the moderators, owners on their sites [#5011](https://github.com/Waiviogit/waivio/issues/5011)
- [posts / sponsors] when a sponsor looks at a sponsored post, he needs to be shown two additional tools: Reject review and Add [user] to blacklist - this is much more convenient than looking for reservations in Earn / Reservations [#5180](https://github.com/Waiviogit/waivio/issues/5180)
- [posts / share] It's time to change Twitter to X, and open the Share to X (and Share to Facebook) link in a new tab. This should work for both Waivio and *.Social.Gifts [#5787](https://github.com/Waiviogit/waivio/issues/5787)
- Separate linked objects list to 2 blocks in posts [#5716](https://github.com/Waiviogit/waivio/issues/5716)
- If images from images.hive are not available, we will request image links directly. [#6193](https://github.com/Waiviogit/waivio/issues/6193)
- [social.gifts / post] The internal link from the comment on Waivio works correctly, but the social.gifts site opens to a blank page. [#6260](https://github.com/Waiviogit/waivio/issues/6260)
- [social.gifts / posts] Post text and pictures are shown incorrectly. Waivio also has a bug. [#6318](https://github.com/Waiviogit/waivio/issues/6318)
- [images / border] Add borders to images in the descriptions of products, businesses, restaurants, lists and posts [#6899](https://github.com/Waiviogit/waivio/issues/6899)


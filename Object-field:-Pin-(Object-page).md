**Pin** - update field that fixing a post to the top of the object feed. Maximum 3 pinned posts.

Add post pinned possible from:
- post: Reviews object tab -> a post -> three dots menu.
Author and post permlink will be pulled up from the post and blocked in modal window.

![image](https://user-images.githubusercontent.com/67378322/226324128-ccad45f0-8553-452c-854a-d4df1690886c.png)

- as object update: Object page -> Edit mode -> left sidebar -> REVIEWS block.
User should add author and post permlink manually.

![image](https://user-images.githubusercontent.com/67378322/235425973-00f921ed-74b0-4117-8ad7-0d1e5f907cb9.png)

### Update modal window

|||
|--|---|
|`AUTHOR`|text field to add post author|
|`PERMLINK`|text field to add post permlink. Permlink - unique identifier that creates when a post was published. ![image](https://user-images.githubusercontent.com/67378322/226326192-a5e14bbe-5fd4-40d2-8c79-b39912b4c228.png)|
|`NOTE`|The pinned post will be displayed at the top of the object's feed. Maximum 3 pinned posts.|

![image](https://user-images.githubusercontent.com/67378322/226326650-e0666bab-c611-4b4b-9eed-ee6cd52221c7.png)

![image](https://user-images.githubusercontent.com/67378322/226326706-d5eabfc0-b658-4cdb-bba0-6813fbd83126.png)

### Update is created
After creating an update, the desired post will be displayed at the top of the object feed with the "Pinned" mark. And feed is refreshed.

![image](https://user-images.githubusercontent.com/67378322/226328816-1f5b9c30-cc2f-4bc6-8040-865f2140cdb2.png)

### Pin update has already existed for the post

There can only be one update with pin per post. It turns out that one user creates, others can do Approve / Reject.
After clicking, on Pin in this post, the user will be redirected to Update tab with only the necessary update.

![image](https://user-images.githubusercontent.com/67378322/226329913-410c8521-366e-4115-b9ac-4b14691ee02d.png)

![image](https://user-images.githubusercontent.com/67378322/226330347-a17df7c6-1e63-41e6-a52f-b8226297a60a.png)


### Easy pin
There is a pin button for posts in the feed for objects on Waivio and social sites. Similar to hearts, users can easily pin posts on object pages. After clicking on the pin, we create a pin update if the user doesn't have one. If the user already has an update,  we either add a like or reject it accordingly. The four states are:
- Not pinned - outline icon;
- Pinned by others - gray icon;
- Pinned by this user - orange icon.

![image](https://github.com/Waiviogit/waivio/assets/67378322/78034dba-33ab-4785-811f-b7573d0d5367)







### Additional task
- Pin fix: Don't wait for active votes if a user creates a pin update. [#6517](https://github.com/Waiviogit/waivio/issues/6517)
- [social.gifts / pin] Add pin for object posts on social.gifts sites. [#6518](https://github.com/Waiviogit/waivio/issues/6518)
- [objects / pinned] on objects when displaying Reviews, replace tag icons with pin. Four states: not pinned, pinned by others, pinned by this user, unpinned by this user [#6176](https://github.com/Waiviogit/waivio/issues/6176)
- [objects / pin] You need to check and put a heart if there is none, if the user pins the post on the recipe (or other objects).
[#6994](https://github.com/Waiviogit/waivio/issues/6994)

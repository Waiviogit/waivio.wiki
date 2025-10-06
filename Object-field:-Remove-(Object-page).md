**Remove** - update field that hides a post from the object feed. Remove has priority above Pin.

Remove post possible from:
- post: Reviews object tab -> a post -> three dots menu.
Author and post permlink will be pulled up from the post and blocked in modal window.

![image](https://user-images.githubusercontent.com/67378322/226324128-ccad45f0-8553-452c-854a-d4df1690886c.png)

- as object update: Object page -> Edit mode -> left sidebar -> REVIEWS block.
User should add author and post permlink manually.

![image](https://user-images.githubusercontent.com/67378322/235425962-3ef887f5-1e98-4d29-91e2-bdbc494845d8.png)

### Update modal window

|||
|--|---|
|`AUTHOR`|text field to add post author|
|`PERMLINK`|text field to add post permlink. Permlink - unique identifier that creates when a post was published. ![image](https://user-images.githubusercontent.com/67378322/226326192-a5e14bbe-5fd4-40d2-8c79-b39912b4c228.png)|
|`NOTE`|The removed post won't show up in the object's feed.|

![image](https://user-images.githubusercontent.com/67378322/235425259-7b999758-3997-4d05-88d2-ce9a1927a9af.png)

![image](https://user-images.githubusercontent.com/67378322/235425299-cf0718d8-a8eb-418b-a70e-f730b022b299.png)

### Update is created
After creating an update, the desired post will be removed (hide) from the object. And feed won't be automatically refreshed.


### Remove update has already existed for the post

There can only be one update with remove per post. It turns out that one user creates, others can do Approve / Reject.
After clicking, on Remove in this post, the user will be redirected to Update tab with only the necessary update.

![image](https://user-images.githubusercontent.com/67378322/235425740-f3908bbb-8fda-415e-a608-3c2bf0fc84f0.png)

![image](https://user-images.githubusercontent.com/67378322/235425820-951fe0f7-e94f-428c-83fc-334e4387c584.png)


### Additional information
- [objects / remove] Restore the remove option in the three-dot menu for posts on objects. [#7845](https://github.com/Waiviogit/waivio/issues/7845)